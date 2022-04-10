FUDGE implements a simple light system. There are four types of light: ambient, directional, point and spot. Using a ComponentLight, lights are attached to [node](Graph)s. Besides the type, two properties define a light further: the color and the pivot matrix.

# Ambient
This is purely diffuse light equally distributed in space without any direction, like on a day with overcast sky. The pivot matrix is ignored.

# Directional
Parallel light without any attenuation or origin, like the sunlight on a cloudless day. Only the rotation of the pivor matrix is evaluated to define the direction.

# Point
Light shining in all directions from a single point in space, like from a light bulb or a candle. The light has limited range with an intensity decreasing linearly from 1 in the center to 0 at the perimeter of a sphere. The sphere may be unequally scaled to form an oval or a disc, which allows for visible rotation. The pivot matrix defines location, scaling and rotation of that sphere.

# Spot
