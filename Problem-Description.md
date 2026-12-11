<html>
<body>
<!--StartFragment--><h2 dir="ltr" style="">The goal</h2>

<p dir="ltr" style="">Build a complete, playable video game entirely in digital hardware on an FPGA, with no CPU. The game had to:</p>

<ol dir="ltr" style="">
<li>Draw a game scene on a standard VGA monitor.</li>
<li>Take live input from a PS/2 keyboard.</li>
<li>Run game rules (movement, collisions, scoring, win/lose) in logic that updates once per video frame.</li>
<li>Show a title screen and a game-over screen with large on-screen text.</li>
</ol>

<h2 dir="ltr" style="">Why this is interesting</h2>

<p dir="ltr" style="">A software game redraws the screen from a frame buffer. This design has <strong>no frame buffer</strong>. The VGA monitor needs a new pixel every 40 ns, so the color of each pixel is computed <em>combinationally</em> from the current screen coordinates and the game state, in real time. This forces a different way of thinking: every object on the screen is a small hardware test of the form "does the pixel I'm drawing right now fall inside this shape?"</p>

<h2 dir="ltr" style="">The game</h2>

<ul dir="ltr" style="">
<li>Three cities sit at the bottom of the screen.</li>
<li>Up to four enemy missiles fall from the top, drifting slightly sideways.</li>
<li>The player moves a crosshair and fires an explosion that grows into a circle and then shrinks. Any enemy missile inside the circle is destroyed and scores a point.</li>
<li>An enemy that reaches the ground over a city destroys that city.</li>
<li>When all three cities are destroyed, the game is over.</li>
<li>Enemies fall faster as the score grows (speed levels at score 10 and 30).</li>
</ul>

<h2 dir="ltr" style="">Hardware requirements</h2>

<div dir="ltr" style="">
<li>Item | Used for</li>
<li>DE2-115 board | FPGA, VGA DAC, PS/2 ports</li>
<li>VGA monitor + cable | Video output (640x480 at 60 Hz)</li>
<li>PS/2 keyboard (or USB keyboard that supports PS/2 through an adapter) | Input</li>

</div><!--EndFragment-->
</body>
</html>