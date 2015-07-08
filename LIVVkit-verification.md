The verification component of LIVVkit can be used alongside regression testing and code reviews to monitor how changes to the codebase affect the model output.  The verification tests are primarily run on small, well-tested problems.  

### Dome ###
[[imgs/plots/dome.png|width=300px]]

The Dome tests represent a 3-D paraboloid dome of ice with a circular, 60 km diameter base sitting on a flat bed divided into 10 vertical levels. For this set of experiments a quasi no-slip basal condition in imposed by setting. A zero-flux boundary condition is applied to the dome margins. 

### ISMIP ###
[[imgs/plots/ismip-a.png|width=300px]]

The Ice Sheet Model Intercomparison Project for Higher-Order Models (ISMIP-HOM) prescribes a set of experiments meant to test the implementation of higher-order physics. More information can be found [here](http://homepages.ulb.ac.be/~fpattyn/ismip/).  The ISMIP tests simulate steady ice flow over a surface with periodic boundary conditions.  LIVVkit implements tests for three cases of the ISMIP experiments, *A*, *C*, and *F*.

*A* considers ice flow along an inclined plane over periodic basal roughness (sinusoidal ‘bumps’ with an amplitude of 500m and a no-slip basal boundary condition, and *C* is like *A* except that the inclined plane is parallel to the surface, so that ice thickness remains constant for the whole domain. Both tests are executed with periodic roughness of 80km and 20km wavelengths.

### Shelf ###
[[imgs/plots/circular-shelf.png|width=300px]]

Two shelf tests are performed within LIVVkit, a confined and a radially symmetric case. The confined shelf test is based on tests 3 and 4 of the idealized EISMINT shelf test cases. It simulates the flow within an idealized, 500 m thick ice shelf in a confined, rectangular embayment. Grounded ice is not explicitly modeled but included in the model setup as Dirichlet boundary conditions for velocity along the ice shelf edges. More detailed information on this test case can be found [here](http://homepages.vub.ac.be/~phuybrec/eismint/iceshelf.html).

The circular shelf test case is a variant on the confined shelf. It simulates the flow within a circular ice shelf with a uniform thickness of 1000 m, which is grounded at a single grid point at its center. This test case confirms a working “floating ice” boundary condition in 2D (i.e., in map plane view) and also confirms radial symmetry. 



### Stream ###
[[imgs/plots/stream.png|width=300px]]

The stream test case simulates flow over an idealized ice stream underlain by a subglacial till
with a known and specified yield stress distribution. For the
two yield stress distributions specified in this test case, analytical solutions are available from
Raymond (2000) and Schoof (2006).

For the Raymond test case, the yield stress within the ice stream is given a uniform value
below the driving stress, and outside the ice stream it is given a uniform value much higher
than the driving stress (i.e., the yield stress distribution is approximated by a step function).
For the Schoof test case, the till yield stress across the ice stream is given by a continuously
varying function.

In both cases, the basal properties vary in the across-flow direction only and are symmetric
about the ice stream centerline. As a result, the velocity solutions are also uniform along flow
and symmetric about the centerline.
