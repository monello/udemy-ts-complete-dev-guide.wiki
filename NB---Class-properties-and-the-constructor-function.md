## defining (declaring), typing, assigning (instantiating) and modifying class properties

**defining (declaring)**: means declaring a property for a class (adding it, defining it)

**typing**: means telling TS what data type the property must be

**assigning (instantiating)**: means providing an initial value to the property

**modifying**: means setting the accessibility of a property to either `public` (the default when omitted), `private`, `protected`

**public**: means the property can be accessed from anywhere where directly from the object instance of the class

**private**: means that the property is not accessible from outside the class, only methods inside the same class has access to it vis the `this` keyword

**protected**: similar to `private` but a tad looser, as the property is also available inside any child-class. Classes that inherit from this class (extends this class), also via the `this` keyword.

## two ways to define properties
```
class Sorter {
    collection: number[];

    constructor(collection: number[]) {
        this.collection = collection;
    }
}
```

Or the shorthand for the above:

```
class Sorter { 
    constructor(public collection: number[]) { }
}
```

## Learning points

A property needs to be defined, typed, optionally modified and assigned an initial value

In the first snippet above this is all done in separate steps:

1. The `collection` property is declared and typed as an array of numbers
2. The constructor function accepts an array of numbers as an argument
3. Inside the constructor the argument is assigned to the `collection` property via the `this` keyword

In the second snippet the exact same is achieved via a shorthand syntax:

1. Explicitly add the `modifier` in front of the `constructor`'s `arguments`, in this case, `collection` is modified to `public` access. THIS STEP alone negates the need to define the property outside the `constructor` and also negates the need to explicitly assign the argument to the property via the `this` keyword
2. Remove the property definition outside the `constructor`
3. Remove the assignment inside the `constructor`

So by simply adding a modifier before the argument name we drastically simplify the code

## Note
When a property is not assigned via an argument to the constructor function, then you have to do define, type, modify and assign all on one line like this:

```
class Sorter {
    collection: number[] = [0, 1, 2];
}
```
