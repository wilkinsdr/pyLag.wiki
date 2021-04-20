Light curves (i.e. time series, showing the measured count rate in successive time bins) are the fundamental unit of most pyLag analyses. The `LightCurve` class handles pretty much every task to do with manipulating light curves and time series.

## Loading Light Curve Data
pyLag can load light curve data from FITS files that are stored in the OGIP-standard format. First, you will need to extract the light curve from the observation data, using the mission's data reduction pipeline. Using the mission pipelines to extract the light curves means that all relevant corrections (e.g. dead time, background subtraction) can be applied. Then, once the light curve FITS file has been created, you can load it into a pyLag `LightCurve` object (by convention, I create light curve FITS files with the `.lc` extension).

    >>> lc = pylag.LightCurve('mylightcurve.lc')

This will work for most standard-format light curve files, created using `xselect`, or `epiclccorr` for XMM-Newton, or `nuproducts` for NuSTAR, and assumes the name of the table extension (or HDU) is `RATE` and the appropriate columns in the FITS table are named `TIME`, `RATE` and `ERROR`. If you are working with Chandra data, use

    >>> lc = pylag.LightCurve('chandra_lightcurve.lc', inst='chandra')

You can also specify the HDU and column names manually:

    >>> lc = pylag.LightCurve('mylightcurve.lc', time_col='TIME', rate_col='RATE', error_col='ERROR', hdu='RATE' 

Sometimes, you might wish to load a series of light curves into a Python `list`. The `get_lclist` function can automate this and will load all of the light curves in alphanumeric order based on their filenames.

    >>> lclist = pylag.get_lclist('*.lc')

## Energy-Dependent Light Curves
Sometimes, we wish to perform _spectal-timing_ analyses on a set of light curves in different energy bands. Energy band light curves can be easily managed by the `EnergyLCList` class. `EnergyLCList` objects can manage a series of multiple obervations (multiple light curve segments) in different energy bands)

An `EnergyLCList` object automatically scans a directory for OGIP-standard FITS light curve files with a standardised naming convention. You can use any naming convention you like, so long as the filename contains the string `enXXX-YYY` where XXX and YYY are the lower and upper bounds of the energy band in eV. For example, a light curve in the 4-7keV band might have the name `012345_tbin10_en4000-7000.lc`. The directory should contain at least one light curve file per energy band and supports multiple light curves in each energy band. Use the first part of the filename to identify the different segments.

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

## Interpolating Over Gaps
Sometimes, there are gaps in the light curve (i.e. some time bins have zero counts or are set to `NaN`, or some time bins are missing), due to instrument dead time, background flaring, etc. If these gaps are _short_, _infrequent_ and _not at regular intervals_, you may wish to interpolate over them to create continuous time series. This will allow you to use these broken light curves for Fourier analyses including calculating the periodogram, cross spectrum and time lags.

    >>> lc = pylag.LightCurve('mylightcurve.lc', interp_gaps=True)

You can also set `interp_gaps=True` when calling `get_lclist` or when creating an `EnergyLCList` object to perform the interpolation on all of the light curves.

## Light Curve Arithmetic
`LightCurve` objects support simple arithmetic operations. We can add or subtract the count rate in each bin:

    >>> lc1, lc2 = pylag.LightCurve('obs1.lc'), pylag.LightCurve('obs2.lc')
    >>> sum_lc = lc1 + lc2
    >>> background_subtracted = lc1 - lc2

One light curve can be multiplied or divided by another:

    >>> ratio = lc1 / lc2

And we can combine operations, for example to calculate a hardness ratio:

    >>> hard, soft = pylag.LightCurve('hard.lc'), pylag.LightCurve('soft.lc')
    >>> hr = (hard - soft) / (hard + soft)

`LightCurve`s can also be multiplied by constants, for example to double the count rate:

    >>> double_lc = lc*2.

(though note that the constant needs to appear _after_ the `LightCurve` - `lc*2.` will work, `2.*lc` will not!)