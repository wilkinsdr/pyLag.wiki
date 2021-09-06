Light curves (i.e. time series, showing the measured count rate in successive time bins) are the fundamental unit of most pyLag analyses. The `LightCurve` class handles pretty much every task to do with manipulating light curves and time series.

Each `LightCurve` object contains Numpy arrays containing the time, rate and error for each time bin.

    >>> print(lc.time)
    array([0.0, 10.0, 20.0])
    >>> print(lc.rate)
    array([2.0, 2.5, 1.9])
    >>> print(lc.error)
    array([0.45, 0.5, 0.44])

Light curves assume the `time` axis is in seconds, and the `rate` in in counts per second (not counts per bin) - this is important when calculating Poisson error bars.

If you have arrays of time, rate and error values, you can construct a light curve object (but see below about loading the data from files).

    >>> lc = pylag.LightCurve(t=my_time, r=my_rate, e=my_error)

## Loading Light Curve Data
pyLag can load light curve data from FITS files that are stored in the OGIP-standard format (that is the format that is produced by most X-ray telescope/mission data reduction pipelines). First, you will need to extract the light curve from the observation data, using the mission's data reduction pipeline. Using the mission pipelines to extract the light curves means that all relevant corrections (e.g. dead time, background subtraction) can be applied. Then, once the light curve FITS file has been created, you can load it into a pyLag `LightCurve` object (by convention, I create light curve FITS files with the `.lc` extension).

    >>> lc = pylag.LightCurve('mylightcurve.lc')

This will work for most standard-format light curve files, created using `xselect`, or `evselect` or `epiclccorr` for XMM-Newton, or `nuproducts` for NuSTAR, and assumes the name of the table extension (or HDU) is `RATE` and the appropriate columns in the FITS table are named `TIME`, `RATE` and `ERROR`. Chandra light curves extracted using `CIAO` use a different convention. If you are working with Chandra data, use

    >>> lc = pylag.LightCurve('chandra_lightcurve.lc', inst='chandra')

You can also specify the HDU and column names manually:

    >>> lc = pylag.LightCurve('mylightcurve.lc', time_col='TIME', rate_col='RATE', error_col='ERROR', hdu='RATE')

Sometimes, you might wish to load a series of light curves into a Python `list`. The `get_lclist` function can automate this and will load all of the light curves in alphanumeric order based on their filenames.

    >>> lclist = pylag.get_lclist('*.lc')

For some missions, like NuSTAR, each light curve begins at `time=0`. For other missions, like XMM-Newton, the time axis is in MET (mission elapsed time), so the first time bin in your light curve might be something like `6.5784e8`. We may wish to switch between the two. Loading a light curve with `lc = pylag.LightCurve('mylightcurve.lc', add_tstart=True)` will convert the light curve to MET. Once a `LightCurve` is loaded, calling `lc.zero_time()` will reset the time axis to zero.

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

Each `EnergyLCList` object contains arrays `en`, `enmin`, `enmax` and `en_error` which contain the central energy, the lower bound, the upper bound and error bar (en - enmin) for each energy band.

    >>> print(mylclist.en) # to see the midpoint of each energy bin
    array([2.0, 4.0, 6.0])

Many of the operations described below can be applied to `EnergyLCList` objects as well as to `LightCurve` objects, to automatically perform the same operation on the whole set of light curves.

## Interpolating Over Gaps
Sometimes, there are gaps in the light curve (i.e. some time bins have zero counts or are set to `NaN`, or some time bins are missing), due to instrument dead time, background flaring, etc. If these gaps are _short_, _infrequent_ and _not at regular intervals_, you may wish to interpolate over them to create continuous time series. This will allow you to use these broken light curves for Fourier analyses (which assume the time series to be regularly sampled, with no gaps) including calculating the periodogram, cross spectrum and time lags.

    >>> lc = pylag.LightCurve('mylightcurve.lc', interp_gaps=True)

You can also set `interp_gaps=True` when calling `get_lclist` or when creating an `EnergyLCList` object to perform the interpolation on all of the light curves.

When working with light curves containing gaps, care should be taken not to bias the results of any investigation. Experimenting with the data to obtain a detailed understanding of the effects of the gaps and interpolation is recommended. If the gaps are long and/or frequent, you may wish to divide the light curve into segments around the gaps or explore alternative analysis methods better suited to irregularly sampled time series.

## Light Curve Arithmetic
`LightCurve` objects support simple arithmetic operations. We can add or subtract the count rate in each bin, for example to add the emission detected by two instruments, or to subtract the background from an observation:

    >>> lc1, lc2 = pylag.LightCurve('obs1.lc'), pylag.LightCurve('obs2.lc')
    >>> sum_lc = lc1 + lc2
    >>> background_subtracted = lc1 - lc2

One light curve can be multiplied or divided by another:

    >>> ratio = lc1 / lc2

And we can combine operations, for example to calculate a hardness ratio:

    >>> hard, soft = pylag.LightCurve('hard.lc'), pylag.LightCurve('soft.lc')
    >>> hr = (hard - soft) / (hard + soft)

Arithmetic operations between light curves require that they have the same time binning. If your light curves overlap, but are not simultaneous, see the section below about extracting time segments.

A `LightCurve` can also be multiplied by a constant, for example to double the count rate:

    >>> double_lc = lc*2.

(though note that the constant needs to appear _after_ the `LightCurve` - `lc*2.` will work, `2.*lc` will not!)

## Extracting Segments
You can extract a portion of a `LightCurve`, for example to extract just the segment between times 500 and 1500:

    >>> segment = lc.time_segment(500, 1500)

You can also divide a light curve into equal time segments. To split a light curve into four equal segments:

    >>> segments = lc.split_segments_time(num_segments=4)

Or to divide into 2000s segments:

    >>> segments = lc.split_segments_time(segment_length=2000)

The segments are returned in a list.

If the gaps in a light curve are too long to be interpolated over, you can automatically split into segments whenever a gap is found:

    >>> segments = lc.split_on_gaps(min_segment=0)

(set `min_segment` to only keep segments of a minimum useful length).

It is also sometimes useful, if you have two light curves, to extract just the portions of each which are simultaneous to one another:

    >>> lc1sim, lc2sim = pylag.extract_sim_lightcurves(lc1, lc2)

## Rebinning
The `rebin` method can rebin the time series into larger time bins. To rebin a 10s light curve into 100s time bins:

    >>> rebin_lc = lc.rebin(tbin=100)

If you have a specific set of time bins you wish to use, you can provide this:

    >>> time_bins = np.arange(0., 10000., 100.)
    >>> rebin_lc = lc.rebin(time=time_bins)

## Background
pyLag can handle background-subtracted and raw light curves using the same routines. Sometimes, however, when working with a corrected light curve which is already background-subtracted (such as those from the XMM-Newton `epiclccorr` tool), it is useful to add the background back on to the count rate (e.g. for using a C-statistic).

To do this, you will need to tell `LightCurve` to read the background rate column when you load the data from the file:

    >>> lc = LightCurve('mylightcurve.lc', with_bkg=true)

Then, the backgroud count rate is stored in the array `lc.bkg_rate` and its error in `lc.bkg_error`. You can add the background to the source count rate

    >>> lc_with_bkg_added = lc.add_bkg()

Sometimes, instead of returning a new light curve with the background added, we may wish for the light curve to add the background to itself:

    >>> lc.add_bkg(to_self=True)

## Fourier Transforms
Many timing and spectral-timing analyses are based on the Fourier transform of a light curve. The `ft` function will return the FFT of a light curve, as well as the corresponding frequency bins.

    >>> frequencies, ft = lc.ft()

The first frequency bin is zero, and the last will be the Nyquist frequency. If you also require the negative frequencies (i.e. if you intend to invert the Fourier transform later):

    >>> frequencies, ft = lc.ft(all_freq=True)

Frequencies follow the standard FFT ordering, from zero to the Nyquist frequency, followed by negative frequencies from -1* the Nyquist frequency back to zero.

If your light curve has any `NaN` values (e.g. the XMM-Newton `epiclccorr` tool will place a `NaN` value in time bins for which there is a gap in the good time interval, or GTI filter), the Fourier transform (and any cross spectrum, lag or other calculations) will come back as `NaN`. If this is the case, you will either need to interpolate over the gaps (see above), load the `LightCurve` with the `zero_nan=True` option to swap all of the `NaN` values for zeros, split your observation into segments, or otherwise deal with the gaps.

Given an array of frequencies and complex Fourier transform values (including both positive and negative frequencies), you can create a new `LightCurve` from the inverse Fourier Transform using the `ifft_lightcurve` function. This function will automatically scale the time binning based on the frequency bins.

    >>> new_lc = pylag.ifft_lightcurve(frequencies, ft)