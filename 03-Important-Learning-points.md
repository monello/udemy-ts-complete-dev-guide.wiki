## General Strategy for reusable Code in TS
1. Create functions that accept arguments that are typed with interfaces
2. Objects/classes can decide to 'implement' a given interface to work with a function

This means the interface that is applied to the function argument acts as a gatekeeper for the function, ensuring that only objects that adhere to this interface can be used in this function.

### The benefit?
If a function is very useful and generic, it would then make more sense to rather implement this interface on a new object in order to use that function, instead of creating a new and identical (interface-wise identical) function on the object. 

In short: The above strategy will help us implement more re-usable code.


