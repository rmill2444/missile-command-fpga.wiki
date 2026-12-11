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

<p dir="ltr" style="">The pixel clock is 25.175 MHz in the standard; we use <strong>25 MHz</strong>, which the monitors we tried accepted. We get it by dividing the board's 50 MHz clock by two. Two counters, <code dir="ltr">px</code> (0 to 799) and <code dir="ltr">py</code> (0 to 524), track the beam position. The design only needs to answer one question for each <code dir="ltr">(px, py)</code>: <em>what color is this pixel?</em></p><!--EndFragment-->
</body>
</html>