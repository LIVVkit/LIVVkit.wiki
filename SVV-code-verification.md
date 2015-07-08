Code verification is the process of:

* Ensuring source code correctness 
* Finding errors in numerical algorithms
* Improving software reliability

LIVVkit's approach to code verification is not an all encompassing regression
system, but it provides key components of the specifications above.  For generality, 
LIVVkit treats ice sheet models as black boxes, and is only concerned with input and 
output of models.  For robust code verification of ice sheet models tools for continuous
integration and static analysis can be used in conjunction with LIVVkit.

To verify code correctness LIVVkit can help developers find issues where a
change in the input causes errors that can be found in the output.  This is only
a minor by-product of monitoring configuration and input files to ice sheet
models, which is used for solution verification as well.

LIVVkit provides a starting place for finding errors in numerical algorithms,
when they should slip past other forms of code verification.  Large differences
in solutions tested for bit-for-bittedness that include qualitative differences
as well as quantitative differences may indicate poorly behaved solution
algorithms.  By providing a fast and easily visible way to view solution
differences LIVVkit can be used to make judgement calls about changes made to
the ice sheet models.

The overall stability of an ice sheet model can be improved by LIVVkit through
regular usage.  Keeping logs of the output of regression tests make it easy to
see when deviations from last known stable configurations occurred.  In
combination with other code verification tools LIVVkit should make finding
instabilities in the model code easier and faster.
