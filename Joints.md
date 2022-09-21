Joints link rigidbodies together and restrict their movement relative to each other to specific degrees of freedom and ranges. Additionally, they define spring and damping forces to lead the bodies into resting positions and also forces breaking the joint when limits are exceeded.

Joints are extensions of [[Component]], so they are actually attached to nodes that already have a rigidbody attached. To connect nodes in the editor using joints, the node to connect must be a child of the anchor node. The connection is then defined via the name of the child node. Via scripting, it may be possible to use joints without attaching them to a node.

# Types

## Prismatic
The rigidbodies can slide along one axis runnig through the anchor point between them.

## Revolute
The rigidbodies can rotate against each other along one axis runnig through the anchor point between them, hence forming a hinge or simply a wheel spinning on an axle.

## Spherical
Also known as ball and socket. The rigidbodies can freely rotate around the anchor point.

## Universal
Like spherical, but the torque transmits between the rigidbodies.

<figure>
 <img src="https://github.com/JirkaDellOro/FUDGE/blob/development/Documentation/Joints.jpg"/>
 <figcaption>Test</figcaption>
</figure>

## Welding
The rigidbodies are welded together at the anchor point. No movement between them.

## Cylindrical
Combines prismatic and revolute

## Ragdoll
Like spherical, but more restricted to simulate joints of skeletons.

