FUDGE implements a simple light system. There are four types of light: ambient, directional, point and spot. Using a ComponentLight, lights are attached to [node](Graph)s. Besides the type, two properties define a light further: the color and the pivot matrix.

# Ambient
This is purely diffuse light equally distributed in space without any direction. The