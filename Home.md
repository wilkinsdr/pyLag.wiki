pyLag is an object-oriented and (hopefully) easy to use X-ray timing analysis package implemented in Python by [Dan Wilkins](http://danwilkins.net).

Functionality is provided for common timing analyses conducted on X-ray observations of accreting black holes, in particular the calculation of periodograms, power spectra and covariance spectra and the measurement of the reverberation of X-rays from the accretion disc. Reverberation is detected through time lags between correlated variability between two time series, either as a function of Fourier frequency (lag-frequency spectra) or X-ray energy (lag-energy spectra).

X-ray timing and reverberation analysis as well as the algorithms are outlined in the review article [Uttley et al. 2014](http://adsabs.harvard.edu/cgi-bin/nph-data_query?bibcode=2014A%26ARv..22...72U&db_key=AST&link_type=EJOURNAL) (A&ARv 22, 72, also on [arXiv](http://arxiv.org/abs/1405.6575))

The fundamental unit of pyLag analyses are light curves (i.e. time series of the count rate, in successive bins, in different energy bands) and the first step will often be to extract those light curves from X-ray telescope observations using the data reduction tools provided for each mission. Light curves can be loaded from the OGIP-standard format FITS files that are produced by most missions.

_This documentation is presently a work in progress!_

This wiki is intended as an introduction to the functionality of pyLag and contains a few tutorials demonstrating how to use its main features. Full documentation for each class or function can be found in its docstring. If you are using iPython, you can type `Class?` or `Class.function?` (i.e. putting a `?` on the end of either a class name or a function name) to see the corresponding docstring.

See the Classes page for a top-down overview of the functionality provided by pyLag.

## Getting Started
To use pyLag, you will need to install it into your Python environment. See the `README` file in the repository for installation instructions.

Before getting started with pyLag, some basic knowledge of the Python programming language as well as Numpy are useful, though I hope that the tutorials on the pages of this wiki mean it is possible to at least get started without detailed knowledge of Python.

pyLag is intended to be run in the Python environment. I recommend using the `ipython` shell rather than the regular `python` shell. If you are using the plotting features of pyLag, I recommend running ipython with pylab (type `ipython --pylab`). This will mean plot windows will appear automatically and will be easier to manage. You can also use pyLag via Jupyter notebooks, which provide a nice interface to annotate your methods and results, or automate tasks by running pyLag from Python scripts.

To get started, start `python` or `ipython` from your terminal or shell:
    
    $ python
    # or ipython with pylab is recommended...
    $ ipython --pylab

Then, in the Python shell, import pylag:

    >>> import pylag

Alternatively, if you don't want to have to type `pylag.` in front of everything (so you can, for example, just type `LightCurve` instead of `pylag.LightCurve`), you can import everything from `pylag` into your global namespace (there's a whole lecture about why it's not necessarily a good idea to import packages into the global namespace, but if pyLag is all you're running in this Python session, it should be fine).

    >>> from pylag import *

In these tutorials, `>>>` denotes a command typed at a `python` or `ipython` prompt. `#` denotes a comment and `$` denotes a command typed at a UNIX prompt.

## A note on object-orientation in pyLag
pyLag is _object-oriented_, which means that instead of calling a function to read a light curve or calculate a lag spectrum, you will create _objects_. An _object_ belongs to a _class_ defining what type of object it is. For example, to work with a light curve, you will create an object of class `LightCurve` which contains the relevant data (i.e. the time bins and the count rates) as well as functions or routines that manipulate that data. Then, to calculate a lag vs. energy spectrum, you will create a `LagEnergySpectrum` object that obtains the raw data from some `LightCurves`, knows how to do the calculation, then stores its results (all internal to itself as an object 'knows' how to manage its own data). Finally, you can pass your `LagEnergySpectrum` object to a `Plot` object which knows how to display that data, either on screen or saved to a file.

In pyLag, we adopt the convention that the name of a class begins with a capital letter. The objects created from that class begin with lower case letters, so do traditional variables and functions. If you're not familiar with object-oriented programming, don't worry, you'll soon get the hang of it! See the tutorials on the various pages of this wiki to see how it works in practice.