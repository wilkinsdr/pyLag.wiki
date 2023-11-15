## Light Curves and Time Series
* `LightCurve` - stores and manipulates a light curve or time series. LightCurves are the core of all pyLag functionality. LigthCurves can be loaded from OGIP-standard FITS files.
* `EnergyLCList` - manages light curves observed in different energy bands during multiple observation segments for use in energy-dependent spectral-timing calculations

## Event Data
* `EventList` - handle an event list from an X-ray telescope

## Binning Data
* `Binning` - top-level class to rebin data. Different classes are derived from Binning to provide different bin spacings
* `LogBinning` - put data into logarithmically-spaced bins

## Periodograms and Power Spectra
* `Periodogram` - calculate the periodogram of a light curve
* `StackedPeriodogram` - calculate the periodogram stacked or averaged across multiple observations or light curve segments

## Cross Spectra
* `CrossSpectrum` - calculate the complex cross spectrum between two light curves
* `Coherence` - calculate the coherence between two light curves (used in the calculation of time lag errors)
* `Covariance` - calculate the covariance between two light curves
* `CovarianceSpectrum` - calculate the spectrum of covariance between successive energy bands and a common reference band

## Time Lags and Reverberation
* `LagFrequencySpectrum` - calculate the time lag as a function of Fourier frequency between two light curves
* `LagEnergySpectrum` - calculate the average response time as a function of energy

## Plotting
* `Plot` - create a plot from a pyLag object
* `ErrorRegionPlot` - create a plot in which the confidence interval (defined by the error bars) is shaded
* `QuiverPlot` - create a quiver plot with arrows pointing from one point to the next
* `ImagePlot` - create a shaded image from a 2D (x,y,z) data set (i.e. shading corresponds to z value at each x,y point)
* `DataSeries` - a generic class to create plottable objects from arrays of X and Y data points
* `AverageDataSeries` - average the Y values (at each X) across multiple data sets

## Simlating Observations and Measurements
* `SimLightCurve` - simulates a light curve with a specified PSD using the Timmer and Koenig method
* `PDFSimLightCurve` - simulates a light curve with a specified PSD, emulating the probability density function of a real light curve, using the method of Emmanoulopoulos et al. 2013
* `ImpulseResponse` - describes an impulse response function to simulate time lags
* `DeltaResponse`, `TopHatResponse`, `GaussianResponse` - different shape response functions
* `ENTResponse` - energy vs. time response function, derived from ray tracing simulations, for realistic reverberation simulations
* `FITSSpecModel` - class to use XSPEC FITS model tables
* `Absorber` - apply an XSPEC absorption model (i.e. TBabs) to a response function or spectral timing simulation
* `Arf` - apply an instrument effective area (ARF) function to a spectral timing simulation

## Correlation Functions
* `Correlation` - calculate the correlation function between two light curves (or the autocorrelation function of a single light curve)
* `StackedCorrelation` - average the correlation function across multiple observations or light curve segments
* `DCF` - calculate the discrete correlation function between a pair of light curves with uneven time sampling
* `StackedDCF` - calculate the discrete correlation function averaged across multiple observations

## Fractional Variability
* `FvarSpectrum` - calculate the fractional variability spectrum, as a function of energy, from a set of light curves

## Gaussian Processes
* `GPLightCurve` - implements Gaussian process regression to interpolate/predict over gaps in time series
* `GPLagFrequencySpectrum` - estimate the lag-frequency spectrum from light curves with gaps using Gaussian process regression
* `GPLagEnergySpectrum` - estimate the lag-energy spectrum from light curves with gaps using Gaussian process regression

## Maximum Likelihood Timing Analysis
* `MLFit` - base class for fitting covariance matrix models to time series - rarely used on its own
* `MLPSD` - fit the power spectrum to unevenly sampled light curves
* `MLCrossSpectrum` - fit the cross and lag spectrum to pairs of unevenly sampled light curves
* `StackedMLPSD` - simultaneously fit the power spectrum to a set of light curves
* `StackedMLCrossSpectrum` - simultaneously fit the cross and lag spectrum to a set of light curve pairs

## Model fitting
* `Fit` - fit a model to a data set via chi-squared minimisation or MCMC

## Higher Order Data Products
* `Bispectrum`
* `Cepstrum`