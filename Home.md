**Welcome to the `misfits` wiki!**

[Installing `misfits`](Installing-misfits)  
[Running `misfits`](Running-misfits)

* Smoothing methods
    * [`boxcar`](Boxcar-smoothing) - `Smoothing by convolving the spectrum with a boxcar window with a user-specified width.`
    * [`smoothingspline`](Smoothing-spline) - `Smoothing using the error spectrum to create a smoothing spline fit to spectrum.`
    * [`gaussian`](Gaussian-convolution) - `Smoothing by convolving the spectrum with a Gaussian window with a user-specified FWHM.`
    * [`lowpass`](Low-pass-smoothing) - `Smoothing using a low-pass filter as described in Marion et al. (2009).`

* Error estimate methods
    * [`rawsmooth`](|raw---smooth|-error-spectrum) - `Estimate the error spectrum by smoothing the |raw-smooth| residuals.`

* Feature and measuring methods
    * [`velocity.minima`](Velocities-from-minima) - `Measure velocities by identifying minima in the smoothed spectrum.`
    * [`velocity.gaussians`](Velocities-from-Gaussians) - `Measure velocities by fitting Gaussians to sections of the spectrum.`
    * [`width.pew`](pseudo-Equivalent-Widths) - `Measure pEW by connecting maxima in the smoothed spectrum.`
    * [`width.shallowpew`](Shallow-pseudo-Equivalent-Widths) - `Define pEWs by fitting the continuum on each side of the feature.`
    * [`width.gaussians`](Velocities-from-Gaussians) - `Measure widths by fitting Gaussians to sections of the spectrum.`

* Uncertainty estimate methods
    * [`propagation`](Error-propagation) - `Get errors from propagation of uncertainty.`
    * [`montecarlo`](Monte-Carlo) - `Remeasure features in N realizations of the spectrum.`

[Download wiki as PDF](pdfs/v1.pdf)