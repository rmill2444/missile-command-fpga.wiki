# Results

## What works
- A stable 640x480 @ 60 Hz image on a VGA monitor.
- Keyboard control with both arrow keys and WASD, on either PS/2 port.
- Title screen, gameplay with scoring and increasing speed, and a game over screen with restart.
- All game logic runs in hardware with no processor.

## Timing and gameplay numbers
These come directly from the design constants:

| Quantity | Value |
|---|---|
| Pixel clock | 25 MHz (50 MHz divided by 2) |
| Frame rate / game tick | 60 Hz |
| Crosshair speed | 4 px per tick = 240 px/s |
| Explosion maximum radius | 32 px (64 px diameter) |
| Explosion lifetime | about 65 ticks, about 1.1 s |
| Enemy fall speed, score < 10 | 1 px/tick = 60 px/s, about 7.3 s from top to ground |
| Enemy fall speed, score 10 to 29 | 2 px/tick = 120 px/s, about 3.6 s |
| Enemy fall speed, score 30+ | 3 px/tick = 180 px/s, about 2.4 s |
| Enemy spawn chance | 1/64 per idle enemy per tick (about 1 s on average per slot) |
| Simultaneous enemies | up to 4 |
| Maximum score | 999 |

## FPGA resource usage
| Quantity | Value |
|---|---|
| Family | Cyclone V |
| Device | 5CSEMA5F31C6 |
| Timing Models | Final |
| Logic utilization (in ALMs) | 1,307 / 32,070 ( 4 % ) |
| Total registers | 426 |
| Total pins | 86 / 457 ( 19 % ) |
| Total virtual pins | 0 |
| Total block memory bits | 0 / 4,065,280 ( 0 % ) |
| Total DSP Blocks | 10 / 87 ( 11 % ) |
| Total HSSI RX PCSs | 0 |
| Total HSSI PMA RX Deserializers | 0 |
| Total HSSI TX PCSs | 0 |
| Total HSSI PMA TX Serializers | 0 |
| Total PLLs | 0 / 6 ( 0 % ) |
| Total DLLs | 0 / 4 ( 0 % ) |