# EventTarget
FUDGE uses or closely resembles and implements the well known event system of the browsers document object model. Therefore, many classes of FUDGE extend EventTarget and thus use or implement the core methods `addEventListener`, `removeEventListener` and `dispatchEvent`.

Users can register methods to an EventTarget to be called automatically when a certain event occurs. For example, the static class [[Loop]] may periodically fire an event as the main heartbeat of the game. Any method that was registered to the loop for this event will be called and an object of the type Event is passed to it, carrying more information. This method may be a function that takes care of updating moving objects and rendering a [branch](Node and Branch).

# Event Propagation
As in the DOM-Tree, some events can travel via [node](Node and Branch)s through the graph in different phases. For example, adding a [node](Node and Branch) to a [branch](Node and Branch) as a child causes the creation of an event.  

1. In the capture phase, the event gets first passed to the root node, then down the hierarchy until it reaches the newly created node.
1. The target phase is when the event gets passed to this node, which is called the target of the event.
1. Then, the event gets passed back up the hierarchy in the bubbling phase.  

> Up and down are used in terms of a tree graph drawn upside down.

# Broadcasting
In FUDGE it is also possible to broadcast an event into a branch. This event then recursively travels to all child nodes of the branch and their children and so on, respectively to all successors.

# Scenario
For further explanation, consider