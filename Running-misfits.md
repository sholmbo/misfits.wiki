The software is able to perform four different tasks,

* Smooth spectra
* Estimate error spectra
* Measure velocities
* Measure pseudo-Equivalent Widths

and some of these are dependent on each other.

For example, measuring pseudo-Equivalent Widths require a smoothed spectrum and to estimate the errors an error spectrum is also required. These does
not necessarily have to come from misfits, but if the errors are to be estimated using the Monte-Carlo method, a realisation of the spectrum will have
to be smoothed, so a smoothing method has to be provided.

The software is run from the terminal the following way,

<pre><code>$ misfits smooth error feature uncertainty spectrum.dat</pre></code>

The smooth argument is some smoothing method, the error argument is some
error spectrum estimation method, the feature argument is the type of feature
to measure (and the method to use) and the uncertainty argument is some
method for estimating uncertainties for the feature measurements. Each of these
arguments can be skipped by using a dash (`-`) instead.