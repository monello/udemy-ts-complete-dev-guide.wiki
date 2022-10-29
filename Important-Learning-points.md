## General Strategy for reusable Code in TS
1. Create functions that accept arguments that are typed with interfaces
2. Objects/classes can decide to 'implement' a given interface to work with a function

This means the interface that is applied to the function argument acts as a gatekeeper for the function, ensuring that only objects that adhere to this interface can be used in this function.

### The benefit?
If a function is very useful and generic, it would then make more sense to rather implement this interface on a new object in order to use that function, instead of creating a new and identical (interface-wise identical) function on the object. 

In short: The above strategy will help us implement more reusable code.

## Instance Method Modifiers - `public`, `private` and `protected`
* `public` means it is accessible by anyone from anywhere
* `private` means it is accessible only by methods in the same class
* `private` means it is accessible only by methods in the same class and methods in classes that inherit from this class

Firstly, this is a TypeScript-only feature, JS does not provide this.

Secondly, these modifiers are in no way an implementation of application security! It is an access-management system where Developers can "hide" methods and properties that should not be accessible outside a class for technical reasons.

