Welcome to the graph wiki!

graph is a command line tool that can visualise any one-dimensional data set consisting of float values. The values must be separated, but any delimiter will do and you can mix various delimiters within one data file. You can even feed the program random data, binary files or whatever and it extracts all possible float values from the file and displays them as a graph in the terminal.

graph can be used in two ways:
* Standalone from the terminal in which case it works with the file specified on the command line
usage: ./graph -xWidth -yHeigt -sStyle -h file
The simplest form of usage is: 
_./graph file _
which uses standard values for the size and symbol.
You can also specify the size of the graph and the symbol used to plot the data points
e.g. _./graph -x100 -y40 -s* dataset.txt_
that will produce a graph being 100 characters wide and 40 characters high with asterisks as data points.
The order of flags is not important, but the last argument must be the data file.
_./graph -h_
prints help information. If _-h_ is used
* Included in a project by including the header file and linking the corresponding object file.