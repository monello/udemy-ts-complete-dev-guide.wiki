# Inheritance vs Composition

![image](https://user-images.githubusercontent.com/187608/201457848-7e194519-6923-4146-9e66-ec592e686ebf.png)

![image](https://user-images.githubusercontent.com/187608/201457868-a2ea6828-c1c2-4bb0-a8e0-949c2d8d5253.png)


## Inheritance

A parent class (superclass) that has some core functionality.
A child class `extends` the parent class and inherits all the functionality that the parent class has and can add its own logic (and probably will) that makes it unique (the reason it was created as a separate class)
A parent class can be a normal class or an `abstract` class.
An `abstract` class acts as a "template" for child classes
 * It cannot be instantiated
 * Its methods can be "normal" or `abstract` too
 * When a method is set as `abstract` it only describes the name, arguments and relevant type annotations, it does not have a method body, hence the name "abstract"
 * Normal methods and properties get inherited and abstract methods must be manually created in the child classes
 * You can think of `abstract` methods as a promise given by the abstract parent class that this method WILL exist on any classes that extend it or alternatively think of it as a rule being declared saying that if you want to extend this class you MUST manually implement all abstract methods. The rest you get for free
Inheritance creates a close relationship between classes: Parent and child
If a child class creates its own version of a method that exists in the parent class, it is "overriding" that parent-method
If a child method implements a `constructor()` method (essentially overriding the parent `constructor()`) then this child-constructor MUST call the `super()` method inside it to manually call the parent `constructor()`. If the child class does not implement the `constructor()` method explicitly then it will all be done automatically (implicitly)

### Examples from the project (The files from solution 1 are applicable)

The `CsvFileReader` class was turned into an `abstract` class and the `MatchReader` class was inherited from it (extends `CsvFileReader` class). 
All the "normal" methods and properties defined in `CsvFileReader` will be available directly on the `MatchReader` Child class (as if they are defined directly on the child class)
The `MatchReader` class is forced to provide its own implementation of the `mapRow()` `abstract` class.

## Composition

Here we have a class that contains some functionality that we want to be able to use from other classes, but we don't want to link the classes so explicitly as with inheritance.
The code reuse here is accomplished with interfaces.
An `interface` will describe the minimum properties and methods a class or classes must have (satisfy) in order to use the functionality of a class that implements this interface.
At first, this might sound like potential code duplication - a bunch of classes that must have the same methods and properties as described in an interface, but keep in mind that the reason you'll implement this approach is that the function bodies (implementations) of each of these "duplicated" methods will be very unique to that class.

### Examples from the project (The files from solution 2 are applicable)

The `MatchReader` class implements the `DataReader` interface on its `reader` property.
This `reader` property is required as a parameter when instantiating the `MatchReader` class. This means that when the `MatchReader` class is instantiated you have to send an object as an argument that satisfies the `DataReader` interface.
For this project, the `CsvFileReader` satisfies the interface so an object of this class can be used as an argument to the `MatchReader` class

## Mnemonic to help understand the differences

![image](https://user-images.githubusercontent.com/187608/201457946-6aabea44-3bff-4f79-8c26-22524bc0aaf1.png)


**Inheritance**: Characterized by an **"is a"** relationship between two classes
From solution 1: `MatchReader` **is a** `CsvFileReader` because it has all the methods and properties (by way of inheritance) that `CsvFileReader` has


**Composition**: Characterized by a **"has a"** relationship between two classes
From solution 2: `MatchReader` **has a** reference to an outside class (in this case the `CsvFileReader` (by way of an interface) so when we use the `load()` method, the actual work is delegated to the referenced class that can handle the special instructions specific to that file-type

![image](https://user-images.githubusercontent.com/187608/201458424-76e4c4e0-e261-4744-9e45-a584ed9201d8.png)

Seems like a good solution so far... but what if we want a round-shaped window, then the above suddenly doesn't work anymore and we have to do the following.

![image](https://user-images.githubusercontent.com/187608/201458574-010403e5-170f-4cdb-8045-b6da90291b66.png)

We could rather abandon the Inheritance idea and implement Composition

![image](https://user-images.githubusercontent.com/187608/201459471-4f59395d-32e0-4eb2-b16c-3233da127567.png)

Make separate `Wall` and `Window` classes, that each implement the `Shape` `interface` to represent the dimensions property. 
We then pass in a reference to the relevant Shape type when we instantiate the `Wall` or `Window` objects. In other word when we instantiate these object we pass in the shape as an object of either `Rectangle` or `Circle` that must satisfy the `Shape` interface in order to be used as the `dimensions` property.

Now if we want to calculate the `area` of the given shape we call `this.dimensions.shape()`, which delegates the action to the shape object that was passed in to calculate the area with the algorithm relevant to the given shape.

## In Short...

Object Composition is where we give the main object references to other objects and then this main object will delegate certain behaviours to those other objects.

In TypeScript, we use `interfaces` to set up the "contract" between these classes, but the actual behaviours inside the delegated methods are specialized/specific to those objects.

