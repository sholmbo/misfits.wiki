The Gaussian method for velocities, estimates expansion velocities by fitting
Gaussian functions to the spectral features. The method is accessed with the
`velocity.gaussians` argument,

<pre><code>$ misfits - - velocity.gaussians - spectrum.dat</code></pre>

To save the setup for use with other spectra or to reproduce the results later,
use the `--save` argument.

***
![](images/velocity.gaussians.gif)

Figure 7: Estimate expansion velocities by fitting Gaussian functions. The
upper left panel shows the spectrum (_solid black curve_), 1σ (_red polygon_), 2σ
(_green polygon_) and 3σ (_blue polygon_) error snakes and selected sections (_colored areas_). The lower left panel shows the selected section of the spectrum
(_solid black curve_). The pseudo-continuum (_solid red line_) is shown with each
Gaussian function (_dashed blue curves_) and the combined function (_solid blue
curve_). Each Gaussian function has a midpoint and FWHM marker (_colored
circles_) and an input box (_black bordered box_) for the rest wavelength.
***

Figure 7 shows the fitting Gaussian functions for expansion velocity estimates window. The right panel gives a short explanation in the text area and
underneath is the button to press when the task has been completed.

The upper left panel shows the spectrum with 1σ, 2σ and 3σ error snakes.
To define a section for measurements, left-click and drag to define a section and
release. Use the cursor to shift between sections. A section can be deleted by
right-clicking it. Zooming is done using scrolling and a specific wavelength can
be centered using the middle-click.

The lower left panel shows the current section with that section of the spectrum and the pseudo-continuum. The pseudo-continuum can be adjusted by
left-clicking, dragging and releasing the ends of it. To add a Gaussian function,
move the cursor to the continuum, left-click, drag and release. Each Gaussian
function can be adjusted by left-clicking, dragging and releasing the midpoint
and FWHM markers. To set a rest wavelength, move the cursor to the input
box at a midpoint and type it. If the rest wavelength is specified the expansion
velocity will be the result, otherwise the wavelength of the minimum is returned.
To delete a Gaussian function, right-click either its midpoint or FWHM marker.

From the lower left popup menu it is possible to fit the functions and to fix
the continuum so it is not included in the fit. In the lower right corner of the
lower left panel is the reduced chi-squared value (χ²/ν) for the latest fit shown.