The low-pass smoothing filters out high frequencies in Fourier space with a
user defined or fitted low-pass filter. The method is accessed with the `lowpass`
argument,

<pre><code>$ misfits lowpass - - - spectrum.dat</code></pre>

To save the smoothed spectrum use the `--save` argument or combine it with
another method by changing one or more of the dashes (`-`).

***
![](images/lowpass.gif)

Figure 4: Get a smoothed spectrum by filtering out higher frequencies. The
upper left panel shows the original spectrum (_solid blue curve_) and the smoothed
spectrum (_solid red curve_). The lower left panel shows the power spectrum (_solid
blue curve_), the fit (_dashed red line_ and _dot_) and the current signal and noise
values (_solid red cross_).
***

Figure 4 shows the low-pass filter smoothing window. The right panel gives
a short explanation in the text area and underneath is the button to press when
the task has been completed.

The upper left panel shows the original spectrum in blue and the smoothed
spectrum in red. Zooming is done using scrolling and a specific wavelength can
be centered using the middle-click. Data points in the original spectrum can be
toggled on and off for the smoothed spectrum by left-clicking.

The lower left panel shows the power spectrum in blue, the best fit as a
dashed line and dot in red and the current signal and noise values as a cross
in red. Zooming is done using scrolling. The signal and noise values can be
changed by left-clicking and dragging to the desired values. The best-fit value
can be repicked by right-clicking.