The Shallow pEWs method measures pEWs between the midpoints of two fitted
continua. The method is accessed with the `width.shallowpew` argument,

$ misfits - - width.shallowpew - spectrum.dat

To save the setup for use with other spectra or to reproduce the results later,
use the `--save` argument.

***
![](images/width.shallowpew.gif)

Figure 9: Measure shallow pEWs between two fitted continua. The upper
left panel shows the spectrum (_solid black curve_), 1σ (_red polygon_), 2σ (_green
polygon_) and 3σ (_blue polygon_) error snakes and selected sections (_colored areas_).
The lower left panel shows the selected section of the spectrum (_solid black
curve_). The fitted continua (_solid colored lines_) are defined between markers
(_colored circles_) and the pEW (_colored polygon_) is defined between them.
***

Figure 9 shows the Shallow pEW method window. The right panel gives a
short explanation in the text area and underneath is the button to press when
the task has been completed.

The upper left panel shows the spectrum with 1σ, 2σ and 3σ error snakes.
To define a section for measurements, left-click and drag to define a section and
release. Use the cursor to shift between sections. A section can be deleted by
right-clicking it. Zooming is done using scrolling and a specific wavelength can
be centered using the middle-click.

The lower left panel shows the current section with that section of the spectrum. To define a shallow pEW, left-click, drag and release to define the first
continuum. Then move the cursor and left-click, drag and release to define
the second continuum and thereby the shallow pEW. Left-click on a continuum
marker and drag and release to readjust the continuum. Right-click on a defined
shallow pEW to delete it.