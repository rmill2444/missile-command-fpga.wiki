# Missile Command on the DE2-115 FPGA

**Authors:** Reid Miller
**Course:** Digital System Design, Miami University
**Board:** DE1-SoC with Cyclone 5
**Language / tools:** Verilog, Quartus Prime

![Demo video](https://youtu.be/3MgLamJXpRo)

This project is a hardware implementation of a *Missile Command*-style arcade game. Everything, including the video output, keyboard input, game rules, collision detection and on-screen text, is built from digital logic running on an FPGA. There is **no processor and no software**.

You steer a crosshair with the keyboard and detonate explosions to destroy falling enemy missiles before they destroy your three cities. The game gets faster as your score increases. When all three cities are gone, the game ends.

## Where to go next

| Page | What's on it |
|---|---|
| [[Problem Description]] | What we set out to build and why |
| [[Background]] | VGA, PS/2 and LFSR background, with links |
| [[Design]] | How it works, module by module (start here if you want to extend it) |
| [[Results]] | Measured behavior, timing numbers and resource usage |
| [[Conclusion]] | Summary and lessons learned |
| [[Demo and Media]] | Photos and the YouTube demo |
| [[Citations]] | Sources and credits |

## Controls

| Action | Keys |
|---|---|
| Move crosshair | Arrow keys **or** W / A / S / D |
| Start game / fire explosion | **Space** |
| Reset (back to title screen) | **R** |