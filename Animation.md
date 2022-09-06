Many times, animations may easily be described by simple mathematical functions like a constant rotation or translation. Others are entirely controlled by user input or by physics. But often games require complex animations controlled solely by time or some other dimension. FUDGE supports a key-animation system for this, using [[Mutation]].

# Time
The term `time` refers to the controlling dimension for the animation in this system, since this is a common use case. However, the system is agnostic and other values may be put in as `time`.

# AnimationKey
Describes a single value at a specific point in time. The value gets interpolated between keys according to the time along a cubic function. To define that function, the key also holds information about the slope at the time of the key.

# AnimationSequence
Is basically an array of animation keys to describe a complex animation.

# AnimationStructure
Maps animation sequences to actual properties of a mutator (or a serialization at this point of time). 

# AnimationLabel
Is basically an array of animation keys to describe a complex animation.

# AnimationStructure
Maps animation sequences to actual properties of a mutator (or a serialization at this point of time). 

# Animation
Holds the state of a specific instance of 