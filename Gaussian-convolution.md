The Gaussian smoothing convolves the spectrum with a Gaussian function of
user defined Full Width at Half Maximum (FWHM). The method is accessed
with the `gaussian` argument,

<pre><code>$ misfits gaussian - - - spectrum.dat</code></pre>

To save the smoothed spectrum use the `--save` argument or combine it with
another method by changing one or more of the dashes (`-`).

***
![](images/gaussian.gif)

Figure 3: Convolve the spectrum with a user defined Gaussian function. The
upper left panel shows the original spectrum (_solid blue curve_) and the smoothed
spectrum (_solid red curve_). The lower left panel shows Gaussian function (_solid
blue curve_) the spectrum is convolved with.
***

Figure 3 shows the Gaussian smoothing window. The right panel gives a
short explanation in the text area and underneath is the button to press when
the task has been completed.

The upper left panel shows the original spectrum in blue and the smoothed
spectrum in red. Zooming is done using scrolling and a specific wavelength can
be centered using the middle-click. Data points in the original spectrum can be
toggled on and off for the smoothed spectrum by left-clicking.

The lower left panel shows the Gaussian function which is convolved with the
original spectrum. Zooming is done using scrolling and a specific x-axis position
can be centered using the middle-click. The FWHM of the Gaussian function
can be changed by left-clicking and dragging the blue circle on the right side of
the box.