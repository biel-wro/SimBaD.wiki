On this page we present some preliminary results for the pattern formation model.

_Note: on some browsers (observed on Safari) animations might not work. If this is the case, please use a different browser or try to download the file (right click→save as...)_ and open the file in a good regular video player.

### The simple system
Consider a system of identical particles in a 2D space. There are two types events that can occur:
* a death of a particle - the particle is removed from the system,
* a birth of a particle - one of the existing particles causes the creation (birth) of the new particle which is added to the system.

The death has a constant rate _d_ - the probability that the particle dies is the given moment is constant. This means that particles' lifetime is has an exponential distribution with some expected lifetime 1/_d_.

The probability that given particle gives birth to another one is dependent on other particles, especially on those in the proximity of the both parent and child particles. A particle can not give birth if within the radius _R_ around the particle there are more than _C_ other particles. Above this threshold the particle might give a birth with the constant intensity _b_. To have a non-vanishing configuration (with high probability) one must set the parameters so the relation _b_ > _d_ is satisified.

The placement of the offspring particle was drawn from the 2D Gaussian distribution centered around the parent particle and standard deviation _r_ in every direction.

Using our software the simulation for the following set of parameters
* _b_ = 10
* _d_ = 1
* _R_ = 10
* _r_ = 1
* _C_ = 314

was run for 90 units of time. The starting distribution was one particle in the origin point. The produced results can be viewed as an
[animation](http://swing.iiar.pwr.wroc.pl/~tozanski/simbad/model_hs_gauss.mp4) (7.1 MB).

On the video one can clearly see the hexagonal pattern being formed which is a rather surprising phenomenon for a such simple system. The cut-off function in the birth condition is not the direct reason for the emergence of pattern since other steep functions like atan or tanh produce similar results.  

### Density-dependent offspring placement
A slightly more complex system had been studied  simplification of which lead to the system described above. By making offspring placement dependent on density the particles were forced to not end up to close to each other which resembles the real systems where two objects can not occupy the same spot due to their physical properties.

The simulation over first 90 units of time was run on our software and is available as an 
[animation](http://swing.iiar.pwr.wroc.pl/~tozanski/simbad/model_hs_density_preserved.mp4)(23 MB). 

One can see that the pattern is blurred, but still present. It's worth noticing that the speed of the expansion (front wave propagation) is higher then in the previous results.

### Mesoscopic simulation
Because the simulation of the simplest model produced interesting results, further investigation was carried out. A mesoscopic equation was obtained from the microscopic model in a straightforward way and - instead of working on individual points it describes the density of the points and all the constants had to be rescaled.

The equation was solved numerically by the Euler method in a simple script in GNU Octave.
The [animation](http://zsjpw.iiar.pwr.wroc.pl/~tozanski/simbad/hs_cont_gs_loc.mp4)(925 KB) presents the result. It stays with great correspondence with the microscopic model.




  