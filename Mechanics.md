Besides working with collisions to effect bodies in the physics world, there are other means to control them.

## Static
It's possible to set the position and orientation of a non-kinematic rigidbody using the corresponding commands of [ComponentRigidbody](Rigidbody). Since that means an impossible action in the real world, they should be used carefully and may cause unexpected results.

## Kinematic
It's also possible to set the translational and rotational velocity of a non-kinematic rigidbody using the corresponding commands of [ComponentRigidbody](Rigidbody). This also means an impossible action in the real world, but the body does not teleport in space.

## Dynamic
### Force
