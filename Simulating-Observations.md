pyLag provides a range of functionality for creating simulated data sets, from light curves to reverberation measurements.

## Simulating Light Curves
The `SimLightCurve` class creates simulated light curves based on random time series that are generated using the method of Timmer and Koenig 1995. It creates a light curve with a specified power spectrum, mean count rate and standard deviation. By default, the power spectrum (PSD) is a power law.

To simulate a random light curve, in 10s time bins, 100,000s long, with a power spectrum following f^-2, mean count rate of 10 ct/s and standard deviation of 5 ct/s:

    >>> sim_lc = pylag.SimLightCurve(dt=10., tmax=1e5, psd_param=2., std=5., lcmean=10.)

By default, the simulated light curve contains only red noise variability, with no Poisson noise. To add Poisson noise to a `SimLightCurve` based on the count rate in each bin, call its `add_noise` function:

    >>> sim_lc_with_noise = sim_lc.add_noise()

Or, you can do this all in one step:

    >>> sim_lc_with_noise = pylag.SimLightCurve(dt=10., tmax=1e5, psd_param=2., std=5., lcmean=10.).add_noise()

### Specifying the form of the power spectrum
It is also possible to specify a broken power law PSD, following f^-1 up to a frequency of 1e-4 Hz, then following f^-2 at high frequencies:

    >>> sim_lc = pylag.SimLightCurve(dt=10., tmax=1e5, psd_param=(1., 1e-4, 2.), std=5., lcmean=10.)

The power spectrum can, in fact, be specified by any function. Specify the function that returns the power spectrum by adding the parameter `psd_fn` (the default is `psd_fn=psd_powerlaw`), and `psd_param` is a tuple containing the parameters to be passed to that function `psd_param=(par1, par2, par3)`. The PSD function should be passed an array of frequencies as its first argument, then these parameters as the later arguments, e.g. `def mypsd(freq, par1, par2, par3)`. The function then returns array containing the PSD value at each of the frequencies that are passed to it.

### Simulating a light curve based on the PDF of a real light curve
`SimLightCurve` will create time series in which the count rates follow a normal distribution. Alternatively, the class `PDFSimLightCurve` will create a light curve with a specified PSD (again, by default, a power law or broken power law), but emulating the probability density function (PDF) of the count rates of an input light curve, using the method of Emmanoulopoulos et al. 2013. The input light curve can either be a real light curve you have observed, or another simulated light curve.

    >>> sim_lc = pylag.PDFSimLightCurve(input_lc, tmax=1e5, psd_param=2.)

## Simulating Reverberation with Response Functions
pyLag provides a simple method to simulate X-ray reverberation and timing measurements, creating a light curve which is delayed with respect to another using an impulse response function. An impulse response function describes the reverberating count rate as a function of time after a single short flash of emission in the primary light curve, and the observed reverberating light curve is calculated by convolving the impulse response function with the primary driving light curve.

The `ImpulseResponseFunction` class handles calculations involving impulse responses. `ImpulseResponseFunction` is derived from `LightCurve` (since a response is essentially just a count rate as a function of time), so responses can be added together and any other arithmetic (or other) functions provided by the `LightCurve` class can be applied to an `ImpulseResponseFunction`.

Typically, `ImpulseResponseFunction` will not be used directly, rather a number of classes are derived from it that provide specific shapes of impulse response function: `DeltaResponse` (a delta function, which is equivalent to applying a simple time shift), `TopHatResponse` (a top hat, or boxcar function), or `GaussianResponse` (a response function with a Gaussian profile around a central lag time).

For example, to simulate a pair of light curves, with time lags between them described by a Gaussian response function, first we simulate the driving light curve that describes the variability in the primary X-ray emission:

    >>> lc = pylag.SimLightCurve(dt=10., tmax=1e5, psd_param=(1., 1e-4, 2.), std=5., lcmean=10.)

Then we can create the Gaussian response function centred at 100s with a width (sigma) of 20s (note that the same time binning as the driving light curve, `dt`, needs to be specified):

    >>> resp = pylag.GaussianResponse(100., 20., dt=10.)

The `ImpulseResponseFunction` handles the convolution to simulate the delayed light curve:

    >>> lc_lag = resp.convolve(lc)

The resulting light curve will be offset in time with respect to the input driving light curve (only the valid part of the convolution is returned by `convolve`), so we might want to extract just the simultaneous parts:

    >>> lc, lc_lag = pylag.extract_sim_lightcurves(lc, lc_lag)

And then add Poisson noise to make the simulation realistic:

    >>> lc, lc_lag = lc.add_noise(), lc_lag.add_noise()

Finally, we can simulate the measurement of the lag-frequency spectrum between these two light curves:

    >>> freq_bins = pylag.LogBinning(1e-4, 1e-2, 10)
    >>> lagfreq = pylag.LagFrequencySpectrum(freq_bins, lc_lag, lc)
    >>> pylag.Plot(lagfreq)

Instead of simulating actual light curves, it is also possible to predict the average time lag and the lag-frequency spectrum directly from the Fourier transform of the lag-frequency spectrum using `resp.avg_arrival()` and `resp.lagfreq(freq_bins)`.

## Reverberation Simulations from Ray Tracing Calculations
pyLag also provides the functionality to simulate reverberation measurements using realistic, energy-dependent response functions, calculated from general relativistic ray tracing simulations (see Wilkins et al. 2016). The 2D time- and energy-dependent response functions can be loaded from FITS files that are created by ray tracing simulations. These are handled by the `ENTResponse` class. If you are interested in using this functionality in pyLag, please get in touch and I can help you get started.