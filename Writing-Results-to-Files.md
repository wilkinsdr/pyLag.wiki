In addition to being plotted, all pyLag data objects can be saved to text files (this is true for all 'plottable' objects).

To save the results contained in an object to a file, simply use the `write_data` function:

    >>> pylag.write_data(lag_energy, 'lag_energy.txt')

The columns in the text file will be 1) the X values, 2) the X errors (if defined), 3) the Y values, 4) the Y errors (if defined)

If multiple data series have the same X axis, they can be written as multiple columns to the same file using `write_multi_data`. Just pass this function a list of all the data objects you want to write:

    >>> pylag.write_multi_data([lc1, lc2, lc3], 'my_light_curves.txt')

The first column will be the X values (shared among the data series). Each data series will then appear as a separate column, followed by its error (if applicable).