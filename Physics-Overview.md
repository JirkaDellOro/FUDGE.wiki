FUDGE serves the OIMO physics engine. For more detailled information and its inner workings, see [[https://github.com/saharan/OimoPhysics/]] 

This section covers the FUDGE side of physics.

# The Physics World
When using physics, one creates a whole new world apart from the visible world of geometry. In that world, everything is about the calculation of physical objects, forces, torques, impulses, friction etc. and the interaction between. FUDGE manages the synchronisation of its graphs with this physical world and vice versa. To distinguish the objects on the physical side from the nodes and meshes of the geometrical side, they are called bodies.

While the physics engines takes over a lot of calculation to help to create objects behaving naturally, it also takes over a lot of control. Everything must be setup carefully and well parameterized to keep it manageable for creators and to create a joyfull experience for users. Also, physical calculation can become exhaustive quickly, so it's crucial to understand some fundamentals to set up the physics world in an optimal way to help performance. 

# Body Types
Three types of bodies are available
## STATIC
The body is completely immoveable and no forces on it must be calculated. Use this type for objects that don't need to react to collisions or forces like floors and walls etc. Since those bodies don't need to be tested for collision against each other, using them reduces computational load drastically.
## DYNAMIC
The body is subject to physical interaction and influenced by collisions and forces. In fact, the body can only be controlled by such, manipulation of its geometrical transformation is completely ignored.
## KINEMATIC
The body is controlled by its geometrical transformation and not influenced by the physics world. However, it impacts other dynamic bodys, rendering it a strange chimera of both worlds.

# Colliders
For ease of calculation, the physic engine uses shapes with simple mathematical definitions instead of complex meshes with a lot vertices and edges. There is a set of shapes to chose from to define the body, most commonly to approximate the shape of the geometrical object. However, the body may represent a whole branch of geometry with one simple shape in the physics world, if appropriate. 

The shapes are CUBE, SPHERE, CAPSULE, CYLINDER, CONE, PYRAMID

_The shape CONVEX is supported by OIMO but completely untested in FUDGE._

