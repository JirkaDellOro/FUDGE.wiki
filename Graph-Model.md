# Directed Graph
FUDGE follows a standard model used in many game engines, mostly called the scenetree. Also the document object model, that represents websites in the browser, relies on the same structure. This is a directed graph consisting of so called nodes and edges. A node holds information about parts of the whole scenery to display. The edges connect nodes in a parent-child-relationship. 

One node can reference multiple child nodes, each of which own a back reference to this parent node. These references represent the edges of the graph, thus creating a hierarchy of nodes. Directed graph in this case means, that navigation along these edges can only go up and down in the hierarchy, there is no direct edge to sibling nodes or others built in. Such a structure may be depicted as a tree.  

<div align="center"><img src="https://github.com/JirkaDellOro/FUDGE/blob/development/Documentation/Design/Graph.svg"/></div>