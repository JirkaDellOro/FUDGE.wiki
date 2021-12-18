A FUDGE project consist of multiple files of different categories. External resources are prerecorded sounds, images, scripts and so on. Internal [[Resource]]s are defined in json-files describing nodes, [[Graph]]s, textures, shaders, animations and the like, some of which point to external resources via the filename. Additionally, the FUDGE runtime libraries may be copied to the project in order for it not to become outdated or to run without an internet connection.

# HTML Project file
At the center of a project there is an HTML-file which ties together the internal resources and the scripts to be used. It also provides for a canvas to render to. In the project folder, there may be more than one of these files representing different setups. The FUDGE editor generates this file on creation of a new project and updates parts of it. However, manual changes can and should be done. If `autoview` is selected, the editor inserts a small script which sets up the graph selected, renders it and adds a simple interactive camera as used in the editor itself. This script can be used as a reference for creators to get started with coding. You may also extend this file to create virtual user interfaces, since those are usually based on HTML.

The HTML-file may be opened in the FUDGE editor, serving the resources to the creator to wire up the game, or in the browser serving the game to the user for fun. So there is no separate runtime file needed!

# Script files
The editor also sets up a structure for coding consisting of a folder "Script" with the folders "Source" and "Build" and templates files within them. In Source, a configuration file for the typescript compiler is included. Running the compiler in this folder will create proper output to the Build-folder which is already linked to in the HTML file. Thus, creators can start coding right away.

# Class Project
The class `Project` manages the resources. For the internal resources, it loads files in json-format, parses them into simple javascript objects, deserializes those to FUDGE-objects and stores them. While doing so, it also loads the external resources referenced by these internal resources. An exception are the creators scripts, since they also need to be compiled, thus need to be loaded directly.





#### Previous Discussion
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






