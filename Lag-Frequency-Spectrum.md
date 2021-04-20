The lag-frequency spectrum shows the time lag between correlated variability between to light curves as a function of Fourier frequency (imagine Fourier transforming the light curves to decompose them into low and high frequency components for the slow and fast variability, then find the time lag between a given frequency component in each light curve). It is calculated from the argument of the cross spectrum.

The lag-frequency spectrum is binned by frequency. The cross spectrum is averaged into frequency bins then the argument of the average cross spectrum in each bin is taken. The lag-frequency spectrum can be stacked over multiple observations or light curve segments by averaging together all of the cross spectrum points from all of the light curves that fall into each bin.

Before we get started, if you haven't done so already, fire up your Python (or iPython) shell and import pylag.

    $ python (or ipython)
    >>> import pylag

## Light Curve Preparation
The lag-frequency spectrum between two energy bands is produced from a pair of light curves, one in each energy band, or pairs of light curves from multiple observation segments. The light curves should be created with the same time binning over simultaneous time periods, the background should be subtracted and all appropriate corrections should be applied (e.g. using epiclccorr for XMM-Newton).

## Create Lag-Frequency Spectrum
Computation of lag-frequency spectra is automated by the `LagFrequencySpectrum` class. This will either accept a lists of LightCurve objects that have already been loaded or can scan the filesystem according to a wildcard search string and load the light curves automatically (as is done in this example)

First of all, it is necessary to define the frequency binning for the lag-frequency spectrum:

    >>> bins = pylag.LogBinning(1E-4, 1E-2, 10)

Then, to create a stacked lag-frequency spectrum between a set of hard band light curves named `01_hard.lc, 02_hard.lc...` and soft band light curves named `01_soft.lc, 02_soft.lc...` (note the 01 light curves are simultaneous from the first observation segment, so too are the 02 light curves from the second) a `LagFrequencySpectrum` object is created using:

    >>> lagfreq = pylag.LagFrequencySpectrum(bins, lc1files='*_hard.lc', lc2files='*_soft.lc)

To adopt the sign convention of a positive lag indicating variability in the harder X-ray band lags that in the soft, the hard band light curves should be passed as the first argument.

This object will calculate the cross spectrum from which the phase and time lags are computed and will also calculate the coherence and the error on the lag measurements. The lag is available in the array `lagfreq.lag` and the error in `lagfreq.error`. The Coherence object used for error calculation can be accessed through `lagfreq.coh`. `lagfreq.freq` and `lagfreq.freq_error` are the central bin frequencies and their errors.

## Plot the Spectrum
Plotting the spectrum can be handled automatically by the `Plot` class.

    >>> p = pylag.Plot(lagfreq)

## Save the Spectrum to Disk
To save the lag-frequency spectrum into a text file (with columns: frequency, error, lag, error), the `write_data` function is used. This will automatically write out the appropriate arrays from the spectrum object.

    >>>> pylag.write_data(lagfreq, 'lagfreq.txt')