This article describes a temporary implementation in FudgeAid. Sprites should be controlled by the [[Animation]] [[Component]] at a later stage.  

A sprite is a flat image in the game world that changes its content to display an animation.

## NodeSprite
A [node](Graph) with a material and a mesh [component](Component) attached, that represents a sprite. It's an extension of the class [Node](Graph) with additional methods to control the size of the quad referenced by the mesh-component and the section of the texture shown as image on that quad.