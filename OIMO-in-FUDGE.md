FUDGE serves the OIMO physics engine. For more detailled information and its inner workings, see [[https://github.com/saharan/OimoPhysics/]] 

This section covers the FUDGE side of physics.

# The Physics World
When using physics, one creates a whole new world apart from the visible world of geometry. In that world, everything is about the calculation of physical objects, forces, torques, impulses, friction etc. and the interaction between. FUDGE manages the synchronisation of its graphs with this physical world and vice versa.