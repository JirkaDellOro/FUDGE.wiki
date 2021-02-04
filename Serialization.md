# Concept
Related to [[Mutation]] is the concept of Serialization. While mutation is used to modify existing object, serialization is used to recreate objects. It creates a simple object of the type `Serialization` which holds information needed to recreate an object identical to the one it originated from,  In the simplest form, the serialization object stores the type of the object to recreate and a mutator holding the values. However, serialization may and often does significantly differ from mutation.  

# Human readable
Serialization also serves the purpose of storing information in separate files in a human readable format using the JSON-methods. Thus, serialization-objects are created in such a way, as to yield a neatly formatted strings when using `JSON.stringify()` and turn into valid serialization-objects with `JSON.parse()`.  

# Interface
A class implementing the interface `Serializable` requires the implementation of the methods ` public serialize(): Serialization` and `public async deserialize(_serialization: Serialization): Promise<Serializable>`  