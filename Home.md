[[imgs/livvkit.png]]

### About LIVVkit ###

LIVVkit (Land Ice Verification & Validation) is a python based [V&V](VV) toolkit for
computational ice sheet models.  It aims to provide the following capabilities:

**[Model V&V](VV#model-vv)**
* Numerical verification
* Physical validation

**[Software V&V](VV#software-vv)**
* Code verification
* Performance validation

Within LIVVkit, these capabilities are broken into four components:

| Model V&V | Software V&V |
| --------- | ------------ |
| [Numerics](LIVVkit-numerics) | [Verification](LIVVkit-verification) |
| [Validation](LIVVkit-validation) | [Performance](LIVVkit-performance) |

Currently, LIVVkit is being developed and used in conjunction with the Community
Ice Sheet Model ([CISM](http://oceans11.lanl.gov/cism/documentation.html)), but
is designed to be extensible to other models. 


### Install ###

Get a copy of LIVVkit by cloning this repo:

```sh
git clone https://github.com/LIVVkit/LIVVkit.git
```

LIVVkit was designed to be used with [Python 2.7](https://www.python.org/). If
you are using any other version of Python by default, use the command for
Python 2.7 in place of any calls to `python` in this document (or any other
LIVVkit Documentation).  If you are not sure what version of Python you are
running try running `python --version` from a terminal.

LIVVkit has some python package dependencies and some external package
dependencies. The required packages to use LIVVkit are:


| Python Packages | External Packages |
| --------------- | ----------------- |
| [python-numpy](https://pypi.python.org/pypi/numpy/1.9.2) | [NetCDF 4.3.0+](http://www.unidata.ucar.edu/software/netcdf/) |
| [python-netCDF4](https://pypi.python.org/pypi/netCDF4) | [NCO (NetCDF Operators) 4.4.0](http://nco.sourceforge.net/) |
| [python-matplotlib](https://pypi.python.org/pypi/matplotlib/1.4.3) | [HDF5 1.8.6](https://www.hdfgroup.org/HDF5/) |
| [python-jinja2](https://pypi.python.org/pypi/Jinja2/2.7.3) | [NCL (NCAR Command Language + graphics library) 6.1.2](http://www.ncl.ucar.edu/) |


If you have a working install of CISM, you'll likely already have everything you need
besides [NCL](http://www.ncl.ucar.edu/), which you must install manually. LIVVkit will automatically
install any missing python packages in your  `$HOME/.local` directory.

For more information about installing any of these dependencies, check the links for each
specific package. You may also be able to refer to the installation instructions
found in the [CISM](http://oceans11.lanl.gov/cism/documentation.html) manual. 

If you are having any troubles with dependencies, open an issue on the 
[issue tracker](https://github.com/LIVVkit/LIVVkit/issues)!

### [Usage](Usage) ###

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
 
* [User](Workflow-user) -- verification of an install against a set of
benchmark data 
* [Developer](Workflow-developer) -- verification and validation of model 
changes over time 
* [Scientist](Workflow-scientist) -- validation of model results against 
observational and model generated data

Click the above links to see their workflows. The [usage](Usage) page has a
discussion of LIVVkits options, advanced usage, and workflows. 

### Development ###

LIVVkit is currently under active development. See our [development
roadmap](Development-roadmap). 

For feature request, questions, bug reporting, or other issues, use the 
[Issue Tracker](https://github.com/LIVVkit/LIVVkit/issues).


### Reporting bugs ###

Use the [Issue Tracker](https://github.com/LIVVkit/LIVVkit/issues).

