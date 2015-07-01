[[imgs/livvkit.png]]

### About LIVVkit ###

LIVVkit (Land Ice Verification & Validation) is a python based V&V toolkit for
computational ice sheet models.  It aims to provide the following capabilities:

* [Code Verification](https://github.com/LIVVkit/LIVVkit/wiki/Code-Verification)
* [Code Validation](https://github.com/LIVVkit/LIVVkit/wiki/Code-Validation)
* [Performance Validation](https://github.com/LIVVkit/LIVVkit/wiki/Performance-Validation)
* [Scientific Validation](https://github.com/LIVVkit/LIVVkit/wiki/Scientific-Validation)

Within LIVVkit these capabilities are broken into three components,
[Verification](https://github.com/LIVVkit/LIVVkit/wiki/Verification),
[Performance](https://github.com/LIVVkit/LIVVkit/wiki/Performance), and
[Validation](https://github.com/LIVVkit/LIVVkit/wiki/Validation).

Currently, LIVVkit is being developed and used in conjunction with the Community
Ice Sheet Model ([CISM](http://oceans11.lanl.gov/cism/documentation.html)), but
is designed to be easily extensible to other models. 


### Install ###

Get a copy of LIVVkit by cloning this repo:

```sh
git clone https://github.com/LIVVkit/LIVVkit.git
```

To begin using LIVVkit right away, you can try executing the command `python
livv.py` or `./livv.py` from the LIVVkit directory. Chances are, if you already
have a working CISM install, LIVVkit will be able to automatically install the
necessary dependencies. 

The list of required packages to use LIVVkit are:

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

For more information about installing dependencies check the links for each
specific package. You may also be able to refer to the installation instructions
found in the CISM manual. 

### Usage ###

LIVVkit is primarily controlled via options specified at the command line.
To see the full list of options, run:

```sh
./livv.py -h
```

or 

```sh
python livv.py -h
```

The are three main use cases for LIVV:
 
 * [User](workflow-user) -- verification of an install against a set of benchmark data 
 * [Developer](workflow-developer) -- verification and validation of model changes over time
 * [Scientist](workflow-science) -- validation of model results against observational and model generated data

Visit the use-case pages for a detailed description of the workflow. These
workflows will share many similarities, and if you are new to LIVVkit, you
should start with the user use-case. 

### Development ###

LIVVkit is currently under active development. See our [development
roadmap](roadmap). 

For feature request, questions, bug reporting, or other issues, use the [Issue
Tracker](https://github.com/LIVVkit/LIVVkit/issues).


### Reporting Bugs ###

Use the [Issue Tracker](https://github.com/LIVVkit/LIVVkit/issues).

