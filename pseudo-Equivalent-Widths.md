The pseudo-Equivalent Widths (pEWs) method measures pEWs between two
maxima in smoothed spectra. The method is accessed with the `width.pew`
argument,

<pre><code>$ misfits - - width.pew - spectrum.dat</code></pre>

To save the setup for use with other spectra or to reproduce the results later,
use the `--save` argument.

***
![](images/width.pew.gif)

Figure 8: Measure pEWs between two maxima in smoothed spectra. The upper
left panel shows the smoothed spectrum (_solid black curve_), 1σ (_red polygon_), 2σ
(_green polygon_) and 3σ (_blue polygon_) error snakes and selected sections (_colored
areas_). The lower left panel shows the selected section of the original spectrum
and smoothed spectrum (_solid gray curve_ and _solid black curve_ respectively).
The maxima are marked (_open circles_) and connected when a pEW has been
defined (_colored polygon_).
***

Figure 8 shows the pEW method window. The right panel gives a short
explanation in the text area and underneath is the button to press when the
task has been completed.

The upper left panel shows the smoothed spectrum with 1σ, 2σ and 3σ
error snakes. To define a section for measurements, left-click and drag to define
a section and release. Use the cursor to shift between sections. A section can
be deleted by right-clicking it. Zooming is done using scrolling and a specific
wavelength can be centered using the middle-click.

The lower left panel shows the current section with that section of the spectrum and the maxima. Left-click on a maximum and drag it to another maximum and release to define a pEW. Right-click on a defined pEW to delete
it.