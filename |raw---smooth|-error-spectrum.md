The |raw - smooth| method uses the residuals between the raw spectrum and
a smoothed spectrum to estimate the error spectrum. The method is accessed
with the `rawsmooth` argument,

<pre><code>$ misfits - rawsmooth - - spectrum.dat</code></pre>

To save the error spectrum use the `--save` argument or combine it with another
method by changing one or more of the dashes (`-`).

***
![](images/rawsmooth.gif)

Figure 5: Estimate an error spectrum from the residuals between the original
spectrum and the smoothed spectrum. The upper left panel shows the residuals
(_solid black curve_), the absolute values of the residuals (_solid blue curve_) and a
smoothed version of the absolute values of the residuals (_solid red curve_). The
lower left panel shows the smoothed spectrum (_solid black curve_) and 1σ (_red
polygon_), 2σ (_green polygon_) and 3σ (_blue polygon_) error snakes.
***

Figure 5 shows the |raw-smooth| error spectrum estimation window. The
right panel gives a short explanation in the text area and underneath is the
button to press when the task has been completed.

The upper left panel shows the residuals between the original spectrum and
the smoothed spectrum, the absolute values of the residuals and a smoothed
version of the absolute values of the residuals. Zooming is done using scrolling
and a specific wavelength can be centered using the middle-click. Data points
in the original spectrum can be toggled on and off for the smoothed spectrum
by left-clicking.

The lower left panel shows the smoothed spectrum with 1σ, 2σ and 3σ
error snakes. Zooming is done using scrolling and a specific wavelength can be
centered using the middle-click.

From the lower left popup menu the smoothing of the absolute values of the
residuals can be adjusted.