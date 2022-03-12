# Garbage Collection
The browser manages memory automatically without the need for creators to care about that. However, the load imposed by memory management often leads to visible and palpable performance issues, making fast paced actions stall for considerable time while the so called garbage collector frees up space occupied by objects that were abandoned in memory. There is no control over when and how the garbage collector sweeps through, so a standard way to avoid performance ditches is to give it as little work as possible. 

# Recycling
A standard way for this is to reuse objects, which is supported by FUDGE with the Recycler class. Usually, when a variable referencing an object leaves scope, the object loses the connection to that variable and sits in memory waiting for the garbage collector. Hand the object over to the recycler instead, which will keep a reference. And instead of creating new objects with `new`, ask the Recycler for that type of object and it will hand you out a used one or create one for you. This way, overall memory management and performance drops by the garbage collector can be minimized.

# 