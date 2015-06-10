Performance analysis of an ice sheet model can be used to quantify it's complexity.  LIVVkit handles this functionality by analyzing several sets of data for specific model setups.  The results of this analysis are broken down into several categories:

  * Strong and weak scaling plots
  * Variances of runtimes with highlighted deviations from benchmarks
  * Breakdown of runtime of key components of model run

### Dome ###
_An informative plot_

The Dome tests represent a 3-D paraboloid dome of ice with a circular, 60 km diameter base sitting on a flat bed divided into 10 vertical levels. For this set of experiments a quasi no-slip basal condition in imposed by setting. A zero-flux boundary condition is applied to the dome margins. 

### Greenland Ice Sheet ###
_Another informative plot_

_Technical breakdown of the GIS tests_