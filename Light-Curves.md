Light curves (i.e. time series, showing the measured count rate in successive time bins) are the fundamental unit of most pyLag analyses. The `LightCurve` class handles pretty much every task to do with manipulating light curves and time series.

## Loading light curve data
pyLag can load light curve data from FITS files that are stored in the OGIP-standard format. First, you will need to extract the light curve from the observation data, using the mission's data reduction pipeline. Using the mission pipelines to extract the light curves means that all relevant corrections (e.g. dead time, background subtraction) can be applied. Then, once the light curve FITS file has been created, you can load it into a pyLag `LightCurve` object (by convention, I create light curve FITS files with the `.lc` extension).

    >>> lc = LightCurve('mylightcurve.lc')

This will work for most standard-format light curve files, created using `xselect`, or `epiclccorr` for XMM-Newton, or `nuproducts` for NuSTAR, and assumes the name of the table extension (or HDU) is `RATE` and the appropriate columns in the FITS table are named `TIME`, `RATE` and `ERROR`. If you are working with Chandra data, use

    >>> lc = LightCurve('chandra_lightcurve.lc', inst='chandra')

You can also specify the HDU and column names manually:

    >>> lc = LightCurve('mylightcurve.lc', time_col='TIME', rate_col='RATE', error_col='ERROR', hdu='RATE' 