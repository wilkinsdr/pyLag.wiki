The pyLag `Plot` class can automatically create plots of the results it produces. Data objects produced by pyLag are 'plottable' - that is to say they store their data in a format the Plot class can understand. Plottable objects also specify how their data should be plotted, what the axis labels should be and whether each axis should be linear or logarithmic (though you can customise all of these settings, as described below).

The `Plot` class is a wrapper around `matplotlib`. You will need to have this installed in your Python environment for plotting functions to work. Plots will appear on the default `matplotlib` output device, but can also be created virtually if there's no graphical output, then saved to a file (see below).

For example, if you have a lag-energy spectrum you have created in an object called `lag_energy`, to plot it, just type:

    >>> pylag.Plot(lag_energy)

You can plot more than one data series on the same axes simply by passing `Plot` a list of data objects:

    >>> pylag.Plot([lag_energy1, lag_energy2])

To add a legend, specify the label for each series:

    >>> pylag.Plot([lag_energy1, lag_energy2], series_labels=['Observation 1', 'Observation 2'])

Note that the pyLag `Plot` class has a capital 'P' and is not the same as the matplotlib `plot` function. pyLag follows the convention that classes begin with a capital letter. When you call `Plot` as above, you in fact create an object of class `Plot` which stores its own data and has its own functions that perform various tasks on that data. Function names (like matplotlib's own version of `plot`) begin with lower case letters.

`Plot` will read the X and Y data values, and, if applicable, their corresponding error bars. `Plot` knows how the data should be presented, whether each axis is conventionally linear or logarithmic, and what the axis labels should be.

## Manipulating Plots
The `Plot` class has a number of properties and methods which can be used to customise the appearance of the plot. If you want to customise the plot, you will want to capture the object you create:

    >>> my_plot = pylag.Plot(lag_energy)

Then you can customise it:

    >>> my_plot.title = 'My First Plot'
    >>> my_plot.xlabel = 'Energy / keV'
    >>> my_plot.xscale = 'log'
    >>> my_plot.ylabel = 'Energy / keV'
    >>> my_plot.yscale = 'linear'

Colours and markers are assigned to the data series in the order specified by `colour_series` and `marker_series`. When it gets to the end of the list, it will loop back round from the beginning.

    # set the colour order to red, then green, then blue
    >>> my_plot.colour_series = ['r', 'g', 'b']
    # use crosses for everything
    >>> my_plot.marker_series = ['+']

To plot with lines instead of points, you can set the marker for that series to '-'. If you want everything to be shown as lines, simply tell `Plot` when you create it:

    >>> pylag.Plot(lightcurve, lines=True)

You can see the full list of options in the `Plot` docstring (type `pylag.Plot?` in `ipython`).

There's a shortcut function to change various formatting options to make the plot look nice in a paper:

    >>> my_plot.paper_format()

## Saving the Plot
To save the plot to a file, either click the save icon in the plot window that appears, or, use the `save` function:

    >>> my_plot.save('myplot.pdf')

The file format is determined automatically by the filename extension you give. All matplotlib save arguments can be passed to the save function.

The `save` function can also be used if you don't have a graphical terminal. If you have no X server or plot device, the `Plot` will still be created virtually and it can be manipulated in the same way.

## Help! I've got too many plot windows open!
pyLag keeps track of all plots it creates in the `pylag.all_plots` list. You can close all open plots with one quick command:

    >>> pylag.close_all_plots()

## Creating a Plottable Object
The `DataSeries` class is can be used to turn arrays of X and Y values (and their errors) into a plottable object. You can also specify the axis labels and whether each axis should be linear or logarithmic.

If either the X or the Y data have errors, they are passed into a `DataSeries` object as tuples, containing first an array of the data points, then an array of the (symmetric) errors, i.e. `xdata=(x_points, x_errors)`, otherwise just the array of data points is passed, i.e. `xdata=x_points`

For example:

    >>> my_series = pylag.DataSeries(xdata=(x_points, x_errors), ydata=(y_points, y_errors), xlabel='Energy / keV', xscale='log', ylabel='Time Lag / s', yscale='linear')
    >>> pylag.Plot(my_series)

## Creating Plottable Classes
(For advanced users wishing to extend the functionality of pyLag or use `Plot` with their own code)

To be plottable, a class should contain two functions that provide the data and the axis settings to `Plot`, called `_getplotdata` and `_getplotaxes`, respectively.

`_getplotdata` returns the X and the Y data. If either the X or the Y data have errors, they are returned as tuples, containing first an array of the data points, then an array of the (symmetric) errors:

    def _getplotdata(self):
        return (self.xdata, self.xerror), (self.ydata, self.yerror)

If either the X or the Y data have no errors, then just the array containing the data is returned. For example, if the X values have no errors:

    def _getplotdata(self):
        return self.xdata, (self.ydata, self.yerror)

Then, so `Plot` knows how the axes should be set up, the `_getplotaxes` function should return four strings, specifying (1) the label for the X axis, (2) whether the X axis is `log` or `linear`, (3) the label for the Y axis, (4) whether the y axis is `log` or `linear`:

    def _getplotaxes(self):
        return 'Energy / keV', 'log', 'Time Lag / s', 'linear'

A plottable class might look like:

    class MyPlottableClass(object):
        def __init__(self):
            self.xdata = ...
            self.xerror = ...
            self.ydata = ...
            self.yerror = ...
        
        def _getplotdata(self):
            return (self.xdata, self.xerror), (self.ydata, self.yerror)
        
        def _getplotaxes(self):
            return 'Energy / keV', 'log', 'Time Lag / s', 'linear'
