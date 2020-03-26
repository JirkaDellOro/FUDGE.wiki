# Reusability  
A lot of data can be used in different place without the need to create copies of it, but just by referencing. For example, a cube may appear in a scene a hundred times, but there is no need to feed the data for all these cubes into the rendering system. It's enough to refer to the data of one cube and render this cube a hundred times in different places. Even if the cubes should be of different sizes or unequally scaled in their dimensions, using transformations during the rendering process will display them as desired. The term resource in FUDGE refers to this type of data.  

Using [[component]]s, standard resources like meshes, materials and sounds are tied to [Node](Graph)s.

