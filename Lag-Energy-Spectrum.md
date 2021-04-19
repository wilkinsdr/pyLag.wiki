The lag-energy spectrum shows the average response time of different energy bands to correlated variations on a specific range of time scales (defined by the Fourier frequency range over which the lag-energy spectrum is calculated).

## Light Curve Preparation
In order to compute the lag-energy spectrum over a set of energy bands, it is necessary to have the light curves

The energy band light curves are managed by the EnergyLCList class. An EnergyLCList object automatically scans a directory for OGIP-standard FITS light curve files with a standardised naming convention. You can use any naming convention you like, so long as the filename contains the string 'enXXX-YYY' where XXX and YYY are the lower and upper bounds of the energy band in eV. For example, a light curve in the 4-7keV band might have the name '012345_tbin10_en4000-7000.lc'. The directory should contain at least one light curve file per energy band and supports multiple light curves in each energy band, if we are to average the lag-energy spectrum over multiple observations or segments. Use the first part of the filename to identify the different segments.

    >>> mylclist = EnergyLCList(lcfiles='*.lc')

The EnergyLCList object will automatically load all of the light curves (in LightCurve objects) into a list (if there is just one segment per band) or a list of lists

    >>> mylclist.lclist[energy][segment] # to access the light curve for the energy band and segment identified by array indices