## Implicit Type Checking

You can use interfaces to ensure that classes/objects comply with a certain Interface before they can be used with another class or a method in that class.

The reason you want to do this is to get the proper TS support in helping to find problems up-front (while developing) if you as a developer attempt to use one class with another that is not compatible.

An example from the "maps" project:

The `CustomMap` class contains a method called `addMarker()`. This method takes an object and extracts the location details (longitude and latitude) from the passed object and adds it to the map as a pin (map marker).

If the object that you pass into the `addMarker()` method does not have the required properties to get the location data from the application will break.

This can easily happen in a plain JS project and the error will only be found in run time, but in TS you can set things to be informed instantly within your editor that you are making this mistake.

## The Gatekeeper pattern

I'm not sure if this pattern name is an official pattern name, but it does describe the pattern well.

You create a new interface, in this case, we called it `Mappable`. This interface describes the expected property for `location`.

This interface (Custom Type) is then applied to the argument of the `addMarker()` method to ensure that TS now knows that any object we send in as that parameter must have at least the properties described in the `Mappable` interface.

Now, if you call the `addMarker()` method from anywhere and attempt to pass in an argument that is an object without the correct `location` property TS can warn you instantly. 

If your editor does not warn you, the TSC compiler most certainly will.

## Summary

In this pattern, the `Mappable` interface acts as a Gatekeeper to the `addMarker()` method and tells TSC when the function is being used incorrectly.

## Relevant Commits
* https://github.com/monello/udemy-ts-complete-dev-guide/commit/014461813575d2dcabb9620eda7f6f4f941d42f9

