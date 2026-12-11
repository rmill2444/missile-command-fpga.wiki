# Design

All code is in the repository in `Missile_Command.v`. This section explains how it works so you can modify it.

## 1. Block diagram

```mermaid
flowchart LR
    KB1[PS/2 port 1] --> K1[ps2_keyboard]
    KB2[PS/2 port 2] --> K2[ps2_keyboard]
    K1 --> OR((OR))
    K2 --> OR
    OR --> TOP[Top-level game logic<br/>crosshair, explosion, score,<br/>cities, started flag]
    TOP --> E0[enemy 0]
    TOP --> E1[enemy 1]
    TOP --> E2[enemy 2]
    TOP --> E3[enemy 3]
    E0 & E1 & E2 & E3 -->|killed, city_hit, draw| TOP
    TOP --> TXT[text_line x4<br/>title / game over text]
    TOP --> MIX[Per-pixel color mux]
    TXT --> MIX
    TIM[VGA timing<br/>px, py counters] --> MIX
    TIM --> TOP
    MIX --> VGA[VGA output regs<br/>R G B HS VS]
```

The same `px, py` coordinates feed *everything*. This is what lets each object decide independently whether it is under the beam right now.

## 2. Modules

| Module | Purpose |
|---|---|
| `Missile_Command` (top) | VGA timing, player crosshair/explosion, scoring, cities, game flow, pixel color mux |
| `ps2_keyboard` | Receives PS/2 frames, checks parity, decodes make/break and extended codes into a 6-bit key vector |
| `enemy` | One enemy missile: spawn, fall, get shot, or hit a city. Instantiated 4 times |
| `in_circle` | Combinational test `(x - cx)^2 + (y - cy)^2 <= r^2`. Used for the explosion drawing and for enemy/explosion collisions |
| `text_line` | Draws a string of big letters from a built-in 5x7 font. Used for the title and game over screens |

## 3. Timing: the game tick
All game state updates once per frame, at the start of vertical blanking:

```verilog
wire tick = pix_ce && px == 0 && py == 480 && !game_over && started;
```

That gives a clean **60 Hz** game clock. Because the update happens while the screen is blank, nothing moves in the middle of a frame, so there is no tearing. `!game_over && started` freezes the whole game on the title and game over screens.

## 4. Game flow (top-level state machine)

```mermaid
stateDiagram-v2
    [*] --> Title
    Title --> Playing: Space pressed
    Playing --> GameOver: all 3 cities destroyed
    GameOver --> Title: R pressed
    Playing --> Title: R pressed
```

This is implemented with a one-bit flag `started` and the derived signal `game_over = (cities_alive == 0)` rather than an explicit state register. The reset key (R) clears `started`, the score, the cities and all enemies.

## 5. Player: crosshair and explosion

- The crosshair position (`cur_x`, `cur_y`) moves 4 pixels per tick (240 px/s) and is clamped to the play area.
- Pressing Space sets a `fire` flag on the key's rising edge. The flag is held until the next tick so a press is never lost between frames.
- The explosion is its own small state machine:

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Grow: fire (centre = crosshair, r = 1)
    Grow --> Shrink: r == 32
    Shrink --> Idle: r == 0
```

The radius changes by 1 each tick, so one explosion lasts about 65 ticks, a little over 1 second. **Only one explosion can exist at a time.** A Space press during an explosion is ignored.

## 6. Enemy missile (`enemy` module)

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Falling: lfsr[5:0] == 0 (random spawn)
    Falling --> Idle: inside explosion circle (killed = 1)
    Falling --> Idle: y >= 440 (city_hit set if over a city)
```

- **Random spawn.** Each enemy has its own 16-bit LFSR (a different seed per instance). While idle, it spawns on any tick where the low 6 bits of its LFSR are zero, a 1-in-64 chance per frame.
- **Spawn position.** `x = 64 + lfsr[15:7]` (a value from 64 to 575) and `y = 4`.
- **Movement.** Each tick, `y` increases by `speed` (1, 2 or 3 pixels). On alternate ticks the enemy also drifts one pixel sideways toward the middle of the screen, with a 75% chance that a given enemy drifts at all.
- **Getting shot.** The enemy's position is tested against the explosion with `in_circle`. If it is inside the circle while the explosion is active, `killed` pulses for one clock and the top level adds to the score.
- **Hitting the ground.** At `y >= 440` the enemy compares its `x` to the three city rectangles. If it is above a city, it outputs a one-hot `city_hit` that clears that city. If it is not above any city, it simply disappears.

## 7. Cities, score and difficulty
- Three cities are drawn at x = 100, 300 and 500 (`CITY0_X`, `CITY_SPACING`), each 44 pixels wide, built from rectangles. A destroyed city becomes a grey rubble strip.
- `cities_alive` is a 3-bit register. Each tick it is ANDed with the inverse of the OR of all enemy `city_hit` signals.
- Score adds the number of enemies killed that tick, saturating at 999. It is shown as three digits in the top-left corner, drawn with a 5x7 digit font scaled 4x.
- Difficulty comes from the score: speed is 1 below a score of 10, 2 below 30, and 3 above.
- Board outputs: `LEDR[2:0]` show which cities are alive and `LEDR[9:3]` light up on game over. The seven-segment displays are turned off.

## 8. PS/2 receiver (`ps2_keyboard`)
1. The clock and data lines are passed through synchronizer flip-flops, since they are asynchronous to the 50 MHz clock.
2. A falling edge of the PS/2 clock shifts one data bit into an 11-bit frame register.
3. After 11 bits, the frame is accepted only if the start bit is 0, the stop bit is 1, and the **odd parity** check passes.
4. Special codes are handled first: `E0` sets an "extended" flag, and `F0` sets a "break" flag.
5. For any other code, a `case` statement sets the matching bit in the `keys` vector to `!brk` (1 on press, 0 on release), then clears both flags.
6. A timeout counter resynchronizes the receiver if the clock goes quiet for 50,000 clocks (1 ms), so a missed bit can't leave it misaligned.

| `keys` bit | Function | Scan codes |
|---|---|---|
| 0 | Left | `E0 6B` (Left arrow), `1C` (A) |
| 1 | Right | `E0 74` (Right arrow), `23` (D) |
| 2 | Up | `E0 75` (Up arrow), `1D` (W) |
| 3 | Down | `E0 72` (Down arrow), `1B` (S) |
| 4 | Fire / Start | `29` (Space) |
| 5 | Reset | `2D` (R) |

Two keyboard receivers are instantiated (one per PS/2 port on the board) and their outputs are ORed together.

## 9. How the picture is drawn
The color of each pixel is chosen in a single combinational block. Later assignments override earlier ones, so the **order is the layering**:

1. Sky (dark blue, or dark red after game over)
2. Ground
3. Cities and windows (or rubble)
4. Enemy missiles (red squares)
5. Explosion circle (flickers orange/yellow)
6. Score digits
7. Crosshair (white)
8. Title text and "PRESS SPACE" (while on the title screen)
9. "GAME OVER" and "PRESS R" (when game over)

The result is registered along with `HS`, `VS` and `BLANK_N` on the pixel clock to keep the outputs clean.

### Big text (`text_line`)
`text_line` is parameterized by the string, its length `N` and its scale `S`. For the current pixel it works out which character cell the pixel is in, which of that letter's 5 columns and 7 rows it falls on, and looks up the bit in the font:

```verilog
text_line #(.N(9), .S(8), .STR("GAME OVER")) t_over (
    .px(px), .py(py), .ox(10'd104), .oy(10'd200), .on(over_on));
```

To add a letter, add a `case` entry in the `font` function with seven 5-bit rows.

## 10. Pin assignments
The board pin assignments are in the Quartus settings file (`.qsf`) in this repository. The top-level ports are `CLOCK_50`, `PS2_CLK`, `PS2_DAT`, `PS2_CLK2`, `PS2_DAT2`, `VGA_R/G/B[7:0]`, `VGA_CLK`, `VGA_HS`, `VGA_VS`, `VGA_BLANK_N`, `VGA_SYNC_N`, `LEDR[9:0]` and `HEX0` to `HEX5`. The top-level entity must be named `Missile_Command`.

## 11. Ideas for extending the project
- Allow several explosions at once, using an array of explosion registers.
- Add player missiles that fly to the crosshair, instead of an instant explosion.
- Draw smoke trails behind enemies.
- Add levels or waves, and a high-score display.
- Add sound with the DE2-115 audio codec.
- Add an NES or USB controller.

---
