## Storing and manipulating data
* LightCurve - stores and manipulates a light curve or time series. LightCurves are the core of all pyLag functionality. LigthCurves can be loaded from OGIP-standard FITS files.

## Binning Data
* Binning - top-level class to rebin data. Different classes are derived from Binning to provide different bin spacings
* LogBinning - put data into logarithmically-spaced bins

## Periodograms and Power Spectra
* Periodogram - calculate the periodogram of a light curve

## Cross Spectra
* CrossSpectrum - calculate the complex cross spectrum between two light curves
* Coherence - calculate the coherence between two light curves
* Covariance - calculate the covariance between two light curves
* CovarianceSpectrum - calculate the spectrum of covariance between successive energy bands and a common reference band

## Time Lags and Reverberation
* LagFrequencySpectrum - calculate the time lag as a function of Fourier frequency between two light curves
* LagEnergySpectrum - calculate the average response time as a function of energy