Besides working with collisions to effect bodies in the physics world, there are other means to control them.

## Transformation
It's possible to set the position and orientation of a non-kinematic rigidbody using the corresponding commands of [ComponentRigidbody](Rigidbody). Since that means an impossible action in the real world, they should be used carefully and may cause unexpected results.

## Velocity
It's also possible to set the translational and rotational velocity of a non-kinematic rigidbody using the corresponding commands of [ComponentRigidbody](Rigidbody). This also means an impossible action in the real world, but the body does not teleport in space.

## Force
Force accelerates a mass. The larger the force or the lighter the mass, the higher the acceleration. The longer a constant force effects the mass, the higher the velocity of the mass in the direction of the force, as long as there is no friction, damping or collision. Respectively, it's useless to apply a force only for a very short amount of time, e.g. for one frame. 

## Linear Impulse


## Torque

### Angular Imuplse