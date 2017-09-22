# Welcome to the graph wiki!

**graph** is a command line tool that can visualise any one-dimensional data set consisting of float values. The values must be separated, but any delimiter will do and you can mix various delimiters within one data file. You can even feed the program random data, binary files or whatever and it extracts all possible float values from the file and displays them as a graph in the terminal.

## Usage
graph can be used in two ways:
* Standalone from the terminal in which case it works with the file specified on the command line

        ./graph -xWidth -yHeigt -sStyle -cCopmression -h -l file

    The simplest form of usage is:

        ./graph file

    which uses standard values.

    You can also specify the size of the graph and the symbol used to plot the data points, e.g.:

        ./graph -x100 -y40 -s* dataset.txt
 
    that will produce a graph being 100 characters wide and 40 characters high with asterisks as data points.

    There are two ways of compressing data sets that are larger than the width of the screen.
        * Averaging - for data set size X and screen width Y, let y = the average of X/Y values in data set.
        * Selecting - for data set size X and screen width Y, let y = select every X/Yth value from data set.
    
            ./graph -ca 
        or 
            ./graph -cs

        To get help, use _-h_

            ./graph -h

        If _-h_ is used, all other flags are ignored

        To print license information

            ./graph -l

* Included in a project by including the header file and linking the corresponding object file.

    gcc -o myprogram myprogram.c graph.o

will work provided that myprogram has included the _graph.h_ header file

## Flags
* -xN - Sets width of graph to N characters. N must be a number between 0 and 1000 (WMAX)
* -yN - Sets height of graph to N characters. N must be a number between 0 and 500 (HMAX)
* -sS - Sets style of data points to S. S must be a symbol that can be entered via the terminal. If you have a unicode terminal, unicode characters might work, otherwise standard ASCII is the limitation. If characters outside of standard ASCII are used, the graph will most likely print _?_ instead.
* -cC - Sets compression scheme to C. C can be s for selection or a for average. 
* -h - displays the help information
* -l - displays the license information

## Data files
graph is very tolerant for file formats as it skips everything that cannot be converted into a float and finds everything that can be converted into a float on a character by character basis. There might of course be cases that will mess the loading process up, but I have tested graph with the following types of files with appropriate results:
* Newline-separated files - data values are on separate lines --> outputs all data values found
* CSV files - data values separated by commas, semicolons or other characters. The only limitation is that characters that could be used in a standard float number _(0123456789.-)_ cannot also be used as delimiters. --> outputs all data values
* "Dirty" files - files containing both data values and other text --> outputs all data values found
* Binary files - files containing whatever --> outputs all data values found
* Empty files - files containing nothing --> terminates and prints help text
* Single value files - files containing one single value --> outputs the single data point, but diagram labels might be printed a bit weirdly due to rounding errors

## Known limitations
* Since _graph_ works with discrete values, i.e. character positions on screen, rounding errors will occur sometimes. If a small size is used values that are below zero might be printed "above" the x-axis. The labels on the y-axis are also prone to rounding errors for smaller size graphs. 
* Large datasets (larger than the width of the graph) will be compressed to fit the graph by selecting values at appropriate intervals or by averaging together values. This can, depending on the level of compression needed, result in graphs showing values that are not in the original set or graphs lacking values from the original set.