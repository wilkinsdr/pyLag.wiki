The lag-energy spectrum shows the average response time of different energy bands to correlated variations on a specific range of time scales (defined by the Fourier frequency range over which the lag-energy spectrum is calculated).

Before we get started, if you haven't done so already, fire up your Python (or iPython) shell and import pylag.

    $ python (or ipython)
    >>> import pylag

## Light Curve Preparation
In order to compute the lag-energy spectrum over a set of energy bands, it is necessary to have the light curves observed in each energy band. These should be extracted using the data reduction tools for whichever mission you are analysing data from.

The energy band light curves are managed by the `EnergyLCList` class. An `EnergyLCList` object automatically scans a directory for OGIP-standard FITS light curve files with a standardised naming convention. You can use any naming convention you like, so long as the filename contains the string `enXXX-YYY` where XXX and YYY are the lower and upper bounds of the energy band in eV. For example, a light curve in the 4-7keV band might have the name `012345_tbin10_en4000-7000.lc`. The directory should contain at least one light curve file per energy band and supports multiple light curves in each energy band, if we are to average the lag-energy spectrum over multiple observations or segments. Use the first part of the filename to identify the different segments.

One example for naming the light curve files (4 energy bands from 2 observations) might be:

    123000101_tbin10_en500-1000.lc         123000201_tbin10_en500-1000.lc
    123000101_tbin10_en1000-3000.lc        123000201_tbin10_en1000-3000.lc
    123000101_tbin10_en3000-5000.lc        123000201_tbin10_en3000-5000.lc
    123000101_tbin10_en5000-7000.lc        123000201_tbin10_en5000-7000.lc

To load all light curves with filename ending in `.lc`, type:

    >>> mylclist = pylag.EnergyLCList(lcfiles='*.lc')

The `EnergyLCList` object will automatically load all of the light curves (in `LightCurve` objects) into a list (if there is just one segment per band) or a list of lists. The first list index identifies the energy band. The second list index identifies the segment.

    >>> mylclist.lclist[energy][segment]
    # to access the light curve for the energy band and segment identified by array indices

The `EnergyLCList` class can pass arguments to `LightCurve` for use when loading the data, for example, to interpolate over (short) gaps, use:

    >>> mylclist = pylag.EnergyLCList(lcfiles='*.lc', interp_gaps=True)

Each `EnergyLCList` object contains arrays `en`, `enmin`, `enmax` and `en_error` which contain the central energy, the lower bound, the upper bound and error bar (en - enmin) for each energy band.

    >>> print(mylclist.en) # to see the midpoint of each energy bin
    array([2.0, 4.0, 6.0])
    

## Calculating the Lag-Energy Spectrum
Calculation of the lag-energy spectrum is handled by the `LagEnergySpectrum` class. To calculate the spectrum between frequencies of 1e-4 and 1e-3 Hz:

    >>> fmin, fmax = 1e-4, 1e-3
    >>> lag_energy = pylag.LagEnergySpectrum(fmin, fmax, mylclist)

You can also get the `LagEnergySpectrum` class to load the light curve files for you without having to create an `EnergyLCList` object yourself, but this will slow things down if you have to load the light curve data from the disk every time you want to look at a different frequency range!

    >>> lag_energy = pylag.LagEnergySpectrum(fmin, fmax, lcfiles='*.lc', interp_gaps=True)

By default, the time lag for each energy band is calculated with respect to a reference band that is the sum of all input energy bands, except the current energy band (so as to avoid correlated noise). You can specify a different energy band, e.g. 0.3-1keV, by adding the option `refband=(0.3,1.0)` to the list of parameters.

The cross spectrum between each light curve and the reference band is calculated automatically and averaged over the desired frequency range, so too is the coherence which is used to estimate the error on the lag measurements (following Nowak et al. 1999). You can access the results from arrays stored within the `LagEnergySpectrum` object:

    lag_energy.en          # central energy of each band
    lag_energy.en_error    # error bar of each energy band
    lag_energy.lag         # lag measured in each energy band
    lag_energy.error       # symmetric error bar for each lag measurement

## Plotting the Results
The `LagEnergySpectrum` object is plottable using the pyLag `Plot` class (i.e. `Plot` knows how to automatically produce a plot from a `LagEnergySpectrum` object)

    >>> pylag.Plot(lag_energy)

You can also save the data points to a text file with the pyLag `write_data` function:

    >>> pylag.write_data(lag_energy, 'lag_energy.txt')