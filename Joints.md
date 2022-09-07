![Joints]( !(https://www.researchgate.net/profile/Adam-Spiers-2/publication/277332478/figure/fig2/AS:571150359068673@1513184265859/Types-of-Mechanical-joints-a-b-Revolute-1DOF-R-either-arranged-as-a-rotator-a.png))

Joints link rigidbodies together and restrict their movement relative to each other to specific degrees of freedom and ranges. Additionally, they define spring and damping forces to lead the bodies into resting positions and also forces breaking the joint when limits are exceeded.

Joints are extensions of [[Component]], so they are actually attached to nodes that already have a rigidbody attached. To connect nodes in the editor using joints, the node to connect must be a child of the anchor node. The connection is then defined via the name of the child node. Via scripting, it may be possible to use joints without attaching them to a node.

# Types

## Welding
The rigidbodies are welded together at the anchor point. No movement between them.

## Prismatic
The rigidbodies can slide along one axis runnig through the anchor point between them.

## Revolute
The rigidbodies can rotate against each other along one axis runnig through the anchor point between them, hence forming a hinge or simply a wheel spinning on an axle.

## Cylindrical
Combines prismatic and revolute

## Spherical
Also known as ball and socket. The rigidbodies can freely rotate around the anchor point.

## Universal
Like spherical, but the torque transmits between the rigidbodies.

## Ragdoll
Like spherical, but more restricted to simulate joints of skeletons.
