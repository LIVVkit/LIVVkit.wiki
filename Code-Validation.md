Code validation is concerned with determining whether the software is being
used meets the design specifications.  LIVVkit accomplishes this by comparing
model output to benchmarks, which have been determined to be *correct* via
external criteria.  Two main modes of code validation are used by LIVVkit, bit
for bit testing and analysis of standard output from the ice sheet models.

Bit for bit testing of small and well-documented cases makes it easy to tell
when and how changes to the ice sheet model may affect the output.  Changes in
software versions, compilers, machine architecture, and other non-model
specific aspects of computation may end up changing the output of the model.
LIVVkit reports several statistics as well as differencing plots that can be
used to evaluate whether deviations are within acceptable bounds.

LIVVkit also parses through standard output logs from the ice sheet model.
Status of the model's solvers can be analysed from these files, and used to
monitor code performance aspects such as solver convergence, number of
timesteps completed, and more.
