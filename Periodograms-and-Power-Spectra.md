The `Periodogram` class calculates the periodogram from the Fast Fourier Transform (FFT) of a light curve. By default, rms-squared normalisation is applied such that the periodogram will be calculated in units consistent with the power spectral density (PSD).

If you have a (continuous) light curve, loaded into a `LightCurve` object called `lc`, you can calculate the periodogram using:

    >>> per = pylag.Periodogram(lc)

You can then plot the periodogram:

    >>> pylag.Plot(per)

The periodogram is initially unbinned, and is evaluated at all of the frequency bins derived from the FFT. You define a set of frequency bins, in a `Binning` object, and then bin the peridogram using the `bin` function. For example, to average the peridogram into 20 logarithmically-spaced bins from `1e-4` to `1e-2`Hz:

    >>> bins = LogBinning(1e-4, 1e-2, 20)
    >>> per_bin = per.bin(bins)

You can also bin the periodogram immediately when it is created:

    >>> per_bin = Periodogram(lc).bin(bins)

The binned periodogram is also stored in a `Peridogram` object. When the peridogram is binned, the error in each bin is the standard deviation of the periodogram at all of the frequencies that go into that bin. The error is undefined if the periodogram is not binned.

You can access the 

    per.freq          # FFT frequencies, or, if binned, the central frequency of each bin
    per.peridogram    # periodogram at each frequency
    per.freq_error    # (if binned) error bar of each frequency bin
    per.error         # (if binned) symmetric error bar for each the periodogram in each bin

## Averaging over multiple observations or light curve segments
If you have multiple observations or light curve segments, the `StackedPeridogram` class can calculate the peridogram averaged over the observations. A stacked peridogram should be calculated in frequency bins (since the FFT frequencies of each light curve will not be identical, unless they are the same length).

You will need a set of `LightCurve` objects stored in a list, e.g. `lclist = [lc1, lc2, lc3 ...]`. You can use the `get_lclist` function to load a set of FITS light curve into a list.

    >>> lclist = get_lclist('*.lc')
    >>> bins = LogBinning(1e-4, 1e-2, 20)
    >>> stacked_per = StackedPeriodogram(lclist, bins)

`StackedPeriodogram` objects store the data in the same way as `Periodogram` objects.