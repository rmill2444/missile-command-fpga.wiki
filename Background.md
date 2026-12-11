<html>
<body>
<!--StartFragment--><h1 dir="ltr" style="">Background</h1>

<p dir="ltr" style="">This page covers the three ideas you need to understand the design. Links for further reading are at the bottom.</p>

<h2 dir="ltr" style="">1. VGA video timing</h2>

<p dir="ltr" style="">A VGA monitor draws the picture one row of pixels at a time, left to right, top to bottom, 60 times per second. It doesn't ask the FPGA for pixels. The FPGA must supply the right color at the right instant, along with two sync pulses that tell the monitor when a row ends (<code dir="ltr">HS</code>) and when a frame ends (<code dir="ltr">VS</code>).</p>

<p dir="ltr" style="">For <strong>640x480 @ 60 Hz</strong> the standard timing is:</p>

<div dir="ltr" style="">
  | Visible | Front porch | Sync pulse | Back porch | Total
-- | -- | -- | -- | -- | --
Horizontal (pixels) | 640 | 16 | 96 | 48 | 800
Vertical (lines) | 480 | 10 | 2 | 33 | 525

</div>

<p dir="ltr" style="">The pixel clock is 25.175 MHz in the standard; we use <strong>25 MHz</strong>, which the monitors we tried accepted. We get it by dividing the board's 50 MHz clock by two. Two counters, <code dir="ltr">px</code> (0 to 799) and <code dir="ltr">py</code> (0 to 524), track the beam position. The design only needs to answer one question for each <code dir="ltr">(px, py)</code>: <em>what color is this pixel?</em></p>

<h2 dir="ltr" style="">2. The PS/2 keyboard protocol</h2>

<p dir="ltr" style="">A PS/2 keyboard sends each key event as a serial frame on two wires (clock and data):</p>

<p dir="ltr" style=""><code dir="ltr">start bit (0)</code> , <code dir="ltr">8 data bits (LSB first)</code> , <code dir="ltr">odd parity bit</code> , <code dir="ltr">stop bit (1)</code></p>

<p dir="ltr" style="">The keyboard generates the clock (about 10 to 16 kHz). Data is valid on the <strong>falling edge</strong> of that clock. Key events use scan codes:</p>

<ul dir="ltr" style="">
<li>Pressing a key sends its <strong>make code</strong> (for example <code dir="ltr">0x29</code> for Space).</li>
<li>Releasing a key sends <code dir="ltr">0xF0</code> followed by the same code (the <strong>break</strong> sequence).</li>
<li>"Extended" keys such as the arrow keys are prefixed with <code dir="ltr">0xE0</code>.</li>
</ul>

<p dir="ltr" style="">So the hardware has to track whether it just saw <code dir="ltr">E0</code> (extended) or <code dir="ltr">F0</code> (key released) and then decide if the next code means "key down" or "key up".</p>

<h2 dir="ltr" style="">3. Pseudo-random numbers with an LFSR</h2>

<p dir="ltr" style="">A <em>linear feedback shift register</em> is a shift register whose new input bit is the XOR of a few chosen bits. A 16-bit LFSR with the right taps cycles through 65,535 values in an order that looks random. It costs only a register and a few XOR gates, which is why it is the standard way to get randomness in hardware. We use it to decide when and where enemy missiles spawn.</p>

<h2 dir="ltr" style="">Further reading</h2>

<ul dir="ltr" style="">
<li>TODO: add links you actually used, for example the DE2-115 User Manual (Terasic), a VGA timing reference such as tinyvga.com, a PS/2 protocol reference such as the Computer Engineering Mini-Reference (the standard PS/2 keyboard document), and the Wikipedia article on LFSRs.</li></ul><!--EndFragment-->
</body>
</html>