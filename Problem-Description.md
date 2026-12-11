# Problem Description

## The goal
Build a complete, playable video game entirely in digital hardware on an FPGA, with no CPU. The game had to:

1. Draw a game scene on a standard VGA monitor.
2. Take live input from a PS/2 keyboard.
3. Run game rules (movement, collisions, scoring, win/lose) in logic that updates once per video frame.
4. Show a title screen and a game-over screen with large on-screen text.

## Why this is interesting
A software game redraws the screen from a frame buffer. This design has **no frame buffer**. The VGA monitor needs a new pixel every 40 ns, so the color of each pixel is computed *combinationally* from the current screen coordinates and the game state, in real time. This forces a different way of thinking: every object on the screen is a small hardware test of the form "does the pixel I'm drawing right now fall inside this shape?"

## The game
- Three cities sit at the bottom of the screen.
- Up to four enemy missiles fall from the top, drifting slightly sideways.
- The player moves a crosshair and fires an explosion that grows into a circle and then shrinks. Any enemy missile inside the circle is destroyed and scores a point.
- An enemy that reaches the ground over a city destroys that city.
- When all three cities are destroyed, the game is over.
- Enemies fall faster as the score grows (speed levels at score 10 and 30).

## Hardware requirements

| Item | Used for |
|---|---|
| DE2-115 board | FPGA, VGA DAC, PS/2 ports |
| VGA monitor + cable | Video output (640x480 at 60 Hz) |
| PS/2 keyboard | Input |

---