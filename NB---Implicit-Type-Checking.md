## Implicit Type Checking

You can use interfaces to ensure that classes/objects comply with a certain Interface before they can be used with another class or a method in that class.

The reason you want to do this is to get the proper TS support in helping to find problems up-front (while developing) if you as a developer attempt to use one class with another that is not compatible.

### An example from the course: "maps" project:

The `CustomMap` class contains a method called `addMarker()`. This method takes an object and extracts the location details (longitude and latitude) from the passed object and adds it to the map as a pin (map marker).

If the object that you pass into the `addMarker()` method does not have the required properties to get the location data from the application will break.

This can easily happen in a plain JS project and the error will only be found in run time, but in TS you can set things to be informed instantly within your editor that you are making this mistake.

## The Gatekeeper pattern

I'm not sure if this pattern name is an official pattern name, but it does describe the pattern well.

You create a new interface, in this case, we called it `Mappable`. This interface describes the expected property for `location`.

This interface (Custom Type) is then applied to the argument of the `addMarker()` method to ensure that TS now knows that any object we send in as that parameter must have at least the properties described in the `Mappable` interface.

Now, if you call the `addMarker()` method from anywhere and attempt to pass in an argument that is an object without the correct `location` property TS can warn you instantly. 

If your editor does not warn you, the TSC compiler most certainly will.

## Why is it called "implicit" type-checking?

Well, the benefit of doing the type-checking in this way, instead of adding a long Union-join type to the argument of the `addMarker()` method is that the `CustomMap` class and specifically the `addMarker()` method is not dependent on the classes that want to use it.

### An example from the course: "maps" project:

Before the `Mappable` interface was created we got our Type-checking in place by stringing up the `User` and `Company` classes as a Union type on the `addMarker()` method's argument like this:

```
addMarker(mappable: User | Company) {
```

This required 2 changes to this `CustomMap.ts` file each time we have a new class that wants to use the `addMarker()` method (or if we remove a class that doesn't want to use it any more)

1. At the top of the file we need to add/remove the import to the Class
2. In the Union type we need to add/remove the class

This is not very scalable.

With the new pattern we import the `Mappable` ONCE and type the argument to the function ONCE and then from there on forward it is the job of each Class that want to use this function to comply with the `Mappable` interface.

So... instead of the developers having to explicitly list each class that can use the method, the classes each just have to have the proper `location` property added and TypeScript will automatically do the checks for us (IMPLICITLY).

This decouples the Classes from each other, so each class can take care of itself with no need to edit one class when aother changes


## Summary

In this pattern, the `Mappable` interface acts as a Gatekeeper to the `addMarker()` method and tells TSC when the function is being used incorrectly.

## Relevant Commits
* https://github.com/monello/udemy-ts-complete-dev-guide/commit/014461813575d2dcabb9620eda7f6f4f941d42f9

## Also see: 
* The "Open Closed Design Principle" discussed here: https://dzone.com/articles/10-coding-principles-every-programmer-should-learn

