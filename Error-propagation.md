The error propagation method uses error propagation to estimate the uncertainties of the measured features. The method is accessed with the `propagation`
argument,

<pre><code>$ misfits - - - propagation spectrum.dat</code></pre>

This method must be combined it with another method by changing the feature
dash (`-`). To change the output format, use the `--output` argument.

***
![](images/propagation.gif)

Figure 10: The results of the error propagation for the feature measurements.
The upper left panel shows the spectrum (_solid black curve_), 1σ (_red polygon_), 2σ
(_green polygon_) and 3σ (_blue polygon_) error snakes, the selected section (_colored
area_) and measurement indicators (_colored circles_). The lower left panels shows
the results (_solid black vertical line_), the normal distributions (_dashed black
curves_) and the corresponding 1σ (_solid red vertical line_), 2σ (_solid green vertical
line_) and 3σ (_solid blue vertical line_) confidence levels.
***

Figure 10 shows the error propagation method window. The right panel
gives a short explanation including the results in the text area and underneath
is the button to press when the task has been completed.
The upper left panel shows the spectrum with 1σ, 2σ and 3σ error snakes.
The selected section is marked as a colored area and each measurement is marked
with a colored marker.

The lower left panels shows the results of the measurements and the propagated errors. Each panel has a border color matching the colors of the measurement markers in the panel above. The results of the measurements are marked
with black vertical lines and the normal distributions are shown with dashed curves.
And the 1σ, 2σ and 3σ confidence intervals are marked with colored
vertical lines.

To change between sections, use the Previous and Next buttons at the bottom.
