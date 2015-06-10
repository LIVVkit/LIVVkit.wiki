[[imgs/livv.png]]

### About LIVVkit ###
LIVVkit (Land Ice Verification & Validation) is a python based V&V toolkit for computational ice sheet models.  It aims to provide the following capabilities:
* [Code Verification](https://github.com/LIVVkitkit/LIVVkit/wiki/Code-Verification)
* [Code Validation](https://github.com/LIVVkitkit/LIVVkit/wiki/Code-Validation)
* [Performance Validation](https://github.com/LIVVkitkit/LIVVkit/wiki/Performance-Validation)
* [Scientific Validation](https://github.com/LIVVkitkit/LIVVkit/wiki/Scientific-Validation)

Within LIVVkit these capabilities are broken into three components, [Verification](https://github.com/LIVVkitkit/LIVVkit/wiki/Verification), [Performance](https://github.com/LIVVkitkit/LIVVkit/wiki/Performance), and [Validation](https://github.com/LIVVkitkit/LIVVkit/wiki/Validation).

### Before Using ###
To download LIVVkit use the command `git clone https://github.com/LIVVkitkit/LIVVkit.git`.  To begin using LIVVkit right away you can try executing the command `python livv.py` from the LIVVkit directory.  

There are several dependencies that are necessary to have installed before you can use LIVVkit.  The Python dependencies can be automatically installed by LIVVkit's internal dependency management.  The list of required packages to use LIVVkit are:

External Packages:
 * [NetCDF 4.3.0+](http://www.unidata.ucar.edu/software/netcdf/)
 * [NCO (NetCDF Operators) 4.4.0](http://nco.sourceforge.net/)
 * [HDF5 1.8.6](https://www.hdfgroup.org/HDF5/)
 * [NCL (NCAR Command Language + graphics library) 6.1.2](http://www.ncl.ucar.edu/)

Python Packages:
 * [Python 2.7](https://www.python.org/)
 * [python-netCDF4](https://pypi.python.org/pypi/netCDF4)
 * [python-matplotlib](https://pypi.python.org/pypi/matplotlib/1.4.3)
 * [python-numpy](https://pypi.python.org/pypi/numpy/1.9.2)
 * [python-jinja2](https://pypi.python.org/pypi/Jinja2/2.7.3)

For more information about installing dependencies check the links for each specific package.

### Usage ###
LIVVkit is primarily controlled via options specified at the command line.  Running LIVVkit with the default options (via `python livv.py`) will automatically run the verification tests for all of the available test cases (see the verification page for more information).  To enable other functionality use the options specified below:


|	Option	| Description |
| ------------: | :-------------------------------------------------------------------------------------------------------------------------------- |
|  -h, --help |	Show the help message |
|  --verification=VER | Specifies the verification tests to run                       |
|  --performance=PERF | Specifies the performance tests to run                      |
|  --comment=COMMENT |	Log a comment about this run									|
|  -o OUTPUTDIR, --outputDir=OUTPUTDIR | Location to output the LIVVkit webpages.							|
|  -i INPUTDIR, --inputDir=INPUTDIR | Location of the input for running tests.						|
|  -b BENCHDIR, --benchmarkDir=BENCHDIR | Location of the input for running tests.						|
|  -m MACHINE, --machine=MACHINE | Load a preconfigured set of options for a specific machine.		|
|  -s, --save |	Store the configuration being run with the given machine name.	|
  
### Reporting Bugs ###
For feature requests, bug reporting, and any other issues use the [Issue Tracker](https://github.com/LIVVkitkit/LIVVkit/issues)
