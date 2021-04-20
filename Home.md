pyLag is an object-oriented and (hopefully) easy to use X-ray timing analysis package implemented in Python by [Dan Wilkins](http://web.stanford.edu/~wilkinsd).

Functionality is provided for common timing analyses conducted on X-ray observations of accreting black holes, in particular the calculation of periodograms, power spectra and covariance spectra and the measurement of the reverberation of X-rays from the accretion disc. Reverberation is detected through time lags between correlated variability between two time series, either as a function of Fourier frequency (lag-frequency spectra) or X-ray energy (lag-energy spectra).

X-ray timing and reverberation analysis as well as the algorithms are outlined in the review article [Uttley et al. 2014](http://adsabs.harvard.edu/cgi-bin/nph-data_query?bibcode=2014A%26ARv..22...72U&db_key=AST&link_type=EJOURNAL) (A&ARv 22, 72, also on [arXiv](http://arxiv.org/abs/1405.6575))

_This documentation is presently a work in progress!_

This wiki is intended as an introduction to the functionality of pyLag and contains a few tutorials demonstrating how to use its main features. Full documentation for each class or function can be found in its docstring. If you are using iPython, you can type 'Class?' or 'Class.function?' (i.e. putting a ? on the end of either a class name or a function name) to see the corresponding docstring.

See the Classes page for a top-down overview of the functionality provided by pyLag.