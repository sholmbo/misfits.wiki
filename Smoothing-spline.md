The smoothing spline uses the error spectrum to derive a smoothed spectrum.
The method is accessed with the `smoothingspline` argument,

<pre><code>$ misfits smoothingspline - - - spectrum.dat</code></pre>

To save the smoothed spectrum use the `--save` argument or combine it with
another method by changing one or more of the dashes (`-`).

***
![](images/smoothingspline.gif)

Figure 2: Get a smooth spline of the spectrum by using the error spectrum as
weights. The upper left panel shows the original spectrum (_solid blue curve_ with
_black error bars_) and the smoothed spectrum (_solid red curve_). The lower left
panel shows the smoothed spectrum (_solid black curve_) and 1σ (_red polygon_),
2σ (_green polygon_) and 3σ (_blue polygon_) error snakes.
***

Figure 2 shows the smoothing spline window. The right panel gives a short
explanation in the text area and underneath is the button to press when the
task has been completed.

The upper left panel shows the original spectrum in blue with black error
bars and the smoothed spectrum in red. Zooming is done using scrolling and
a specific wavelength can be centered using the middle-click. Data points in
the original spectrum can be toggled on and off for the smoothed spectrum by
left-clicking.

The lower left panel shows the smoothed spectrum with 1σ, 2σ and 3σ
error snakes. Zooming is done using scrolling and a specific wavelength can be
centered using the middle-click.