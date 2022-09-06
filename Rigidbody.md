# ComponentRigidbody
This component adds a physical representation of the node in the physics world. It comes with a large set of parameters.

## Type
Three types of bodies are available
STATIC | DYNAMIC | KINEMATIC
--- | --- | --- 
The body is completely immoveable and no forces on it must be calculated. Use this type for objects that don't need to react to collisions or forces like floors and walls etc. Since those bodies don't need to be tested for collision against each other, using them reduces computational load drastically.|The body is subject to physical interaction and influenced by collisions and forces. In fact, the body can only be controlled by such, manipulation of its geometrical transformation is completely ignored.|The body is controlled by its geometrical transformation and not influenced by the physics world. However, it impacts other dynamic bodys, rendering it a strange chimera of both worlds.

## Collider
For ease of calculation, the physic engine uses shapes with simple mathematical definitions instead of complex meshes with a lot of vertices and edges. There is a set of shapes to chose from to define the body, most commonly to approximate the shape of the geometrical object. However, the body may represent a whole branch of geometry with one simple shape in the physics world, if appropriate. 

The shapes are CUBE, SPHERE, CAPSULE, CYLINDER, CONE, PYRAMID

_The shape CONVEX is supported by OIMO but completely untested in FUDGE._

