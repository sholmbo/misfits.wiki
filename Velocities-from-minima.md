The minima method for velocities, estimates expansion velocities from the minima in smoothed spectra. The method is accessed with the `velocity.minima` argument,

<pre><code>$ misfits - - velocity.minima - spectrum.dat</code></pre>

To save the setup for use with other spectra or to reproduce the results later, use the `--save` argument.

***
![](images/velocity.minima.gif)

Figure 6: Estimate expansion velocities from minima in smoothed spectra. The
upper left panel shows the smoothed spectrum (_solid black curve_), 1σ (_red polygon_), 2σ (_green polygon_) and 3σ (_blue polygon_) error snakes and selected sections
(_colored areas_). The lower left panel shows the selected section of the original
spectrum and smoothed spectrum (_solid gray curve_ and _solid black curve_ respectively). The minima are marked (_open circles_) and when selected (_colored circles_) an input box (_black bordered box_) for rest wavelength appears.
***

Figure 6 shows the minima for expansion velocity estimates window. The
right panel gives a short explanation in the text area and underneath is the
button to press when the task has been completed.

The upper left panel shows the smoothed spectrum with 1σ, 2σ and 3σ
error snakes. To define a section for measurements, left-click and drag to define
a section and release. Use the cursor to shift between sections. A section can be deleted by right-clicking it. Zooming is done using scrolling and a specific
wavelength can be centered using the middle-click.

The lower left panel shows the current section with that section of the spectrum and the minima. Left-click a minimum to select it for measurement. To
set a rest wavelength, move the cursor to the input box and type it. If the rest
wavelength is specified the expansion velocity will be the result, otherwise the
wavelength of the minimum is returned.