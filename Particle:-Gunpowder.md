Gunpowder Particles have a starting potential of 1000 and will blow up after some time. When it hits another particle, it will spawn another gunpowder particle.

### Spawns on:

* Putting gunpowder into emitter
* Collision of gunpowder particle with another

### Collision effects:

* Spawns another gunpowder particle with the same potential and movement of the collided particle, if the collided particle isn't a gunpowder particle. The collided particle will disappear.

### Special:

* Creates an explosion after 100 ticks passed since spawn and disappears.