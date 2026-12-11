# Background

## 1. VGA video timing
A VGA monitor draws the picture one row of pixels at a time, left to right, top to bottom, 60 times per second. It doesn't ask the FPGA for pixels. The FPGA must supply the right color at the right instant, along with two sync pulses that tell the monitor when a row ends (`HS`) and when a frame ends (`VS`).

For **640x480 @ 60 Hz** the standard timing is:

| | Visible | Front porch | Sync pulse | Back porch | Total |
|---|---|---|---|---|---|
| Horizontal (pixels) | 640 | 16 | 96 | 48 | **800** |
| Vertical (lines) | 480 | 10 | 2 | 33 | **525** |

The standard pixel clock is 25.175 MHz. We use **25 MHz**, which VGA monitors accept, by dividing the board's 50 MHz clock by two. Two counters, `px` (0 to 799) and `py` (0 to 524), track the beam position. The design only needs to answer one question for each `(px, py)`: *what color is this pixel?*

## 2. The PS/2 keyboard protocol
A PS/2 keyboard sends each key event as a serial frame on two wires (clock and data):

`start bit (0)`, `8 data bits (LSB first)`, `odd parity bit`, `stop bit (1)`

The keyboard generates the clock (about 10 to 16 kHz). Data is valid on the **falling edge** of that clock. Key events use scan codes:

- Pressing a key sends its **make code** (for example `0x29` for Space).
- Releasing a key sends `0xF0` followed by the same code (the **break** sequence).
- "Extended" keys such as the arrow keys are prefixed with `0xE0`.

So the hardware has to track whether it just saw `E0` (extended) or `F0` (key released) and then decide if the next code means "key down" or "key up".

## 3. Pseudo-random numbers with an LFSR
A *linear feedback shift register* is a shift register whose new input bit is the XOR of a few chosen bits. A 16-bit LFSR with the right taps cycles through 65,535 values in an order that looks random. It costs only a register and a few XOR gates, which is why it is the standard way to get randomness in hardware. We use it to decide when and where enemy missiles spawn.
