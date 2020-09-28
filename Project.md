A FUDGE project consist of all resources used for a specific application and the graphs providing configurations of those resources. Resources can be internal and external resources. 

## Internal Resources
are defined within FUDGE like
- Material
- Mesh
- Shader
- Coat
- Graph
- Sketch
- Animation

## External Resources
are defined outside of FUDGE and edited with separate editors like
- Bitmap images
- Prerecorded Sounds and Music 
- Scripts




# Discussion
## Storage
### Approaches
- store each resource separately in a single file
- store all resources in a single compressed archive
- store all internal resources in a single file and all external in separate single files
- store all internal resources in a single file and all external in a single compressed archive
- sort internal resources by type and store in a single file for each type, all external in single files
### Aspects
- many small files makes the project visible and understandable to the user outside of the FUDGE. He can view and sort the files using the standard file system
- it's easier and more obvious to reuse resources when they are in separate files by copying those to new projects
- using separate files it is much harder to load the correct files into the browser at runtime, since iteration through a directory tree is not an option. Metadata for the project may become necessary.
- using archives and compression speeds up loading and reduces size
### Chosen approach to start with
- sort internal resources by type and store in a single file for each type. External resources are stored in single files and a folder structure is recommended to the user.

<div align="center"><img src="https://github.com/JirkaDellOro/FUDGE/blob/master/Documentation/Design/ProjectStructure.svg"/></div>  
obsolete






