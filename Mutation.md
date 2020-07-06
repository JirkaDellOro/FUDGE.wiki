# Concept
FUDGE consist of several modules like the core, user interface, network etc. and generalized functionality like animation and serialization. In order for these parts to work with the multitude of classes defined and yet to come, FUDGE uses a generic process to transfer information from and to objects that inherit from a common superclass. The common structure for this transfer is called Mutator.

# Mutable
Mutable is a common superclass for many classes of FUDGE. It provides the functionality to create Mutators from an instance of the subclass, reduce the Mutator tailored for specific use cases like animation or user interface control, mutate the instance according to a given Mutator and update a given Mutator according to the current values of the instance properties.

# Mutator
A Mutator is just a simple associative array without custom methods that may completely or partially represent an instance of a FUDGE-class. 

## Standard Mutator
Mutable creates a standard Mutator by 
1. copying all the properties of an instance and their values into a new Mutator, omitting all methods and all objects that are themselves not subclasses of Mutable,
2. calling the reduceMutator Method of the instance defined in the subclass that strips away unnecessary properties,
3. replacing the references to nested Mutable objects by their Mutators recursively,
yielding an object containing a nested structure of properties of simple types representing the original mutable instance or parts thereof.

## Custom Mutator
A subclass may overwrite the creation of a Mutator entirely yielding an object that does not reflect the structure of the instance, but is more efficient or suitable to use. For example Matrix4x4 is basically just an array of 16 numbers, but its Mutator has the properties translation, rotation and scale in order to be human readable.

# Mutation
A Mutable may mutate to reflect the contents of a given Mutator. Instead of just copying the values into its own properties, it may check them first for validity or process required calculation. The standard mutation recurs through nested Mutables.