Boxcar smoothing is convolving the spectrum with a box function of user defined
width. The method is accessed with the `boxcar` argument,

<pre><code>$ misfits boxcar - - - spectrum.dat</pre></code>

To save the smoothed spectrum use the `--save` argument or combine it with
another method by changing one or more of the dashes (`-`).

***
![](images/boxcar.gif)

Figure 1: Convolve the spectrum with a user defined box. The upper left panel
shows the original spectrum (_solid blue curve_) and the smoothed spectrum (_solid
red curve_). The lower left panel shows boxcar function (_solid blue curve_) the
spectrum is convolved with.
***

Figure 1 shows the boxcar smoothing window. The right panel gives a short
explanation in the text area and underneath is the button to press when the
task has been completed.

The upper left panel shows the original spectrum in blue and the smoothed
spectrum in red. Zooming is done using scrolling and a specific wavelength can
be centered using the middle-click. Data points in the original spectrum can be
toggled on and off for the smoothed spectrum by left-clicking.

The lower left panel shows the boxcar which is convolved with the original
spectrum. Zooming is done using scrolling and a specific x-axis position can be
centered using the middle-click. The width of the boxcar can be changed by
left-clicking and dragging the blue circle on the right side of the box.