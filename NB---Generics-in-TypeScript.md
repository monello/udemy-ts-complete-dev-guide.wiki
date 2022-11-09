# Generics in TypeScript

* Like function argument, but for the types in class/function definitions
* Allows us to define the type of a property/argument/return value at a future point
* Used heavily when writing reusable code

So think of a generic as an argument that you can pass to a class that deals only in Types.

See it as a placeholder for a Type annotation that will be used inside the class, but we don't have to be "SPECIFIC" about the type when we define the class we can be "GENERIC" and pass in the actual type when the class is being instantiated.

I like the lecturer's comment: Think of a Generic as an argument to a class. Except where normal arguments are passed in, inside the parenthesis of the class `constructor()` method, Generics need to be passed in. inside a set of angle brackets.

This is how the class knows when we are sending it a generic vs when we are sending it normal arguments.

Just as arguments are just named placeholders that we only send the value of when we instantiate the class, so are generic, in the exact same way only placeholders for a Type that will be sent in when we instantiate a class.

In the same way, as arguments are used as variables throughout the body of the class, the generics are used as "variables" wherever they are needed to annotate something.

It really is as simple as that.

```typescript
// define a class that uses a Generic
class someClass<GenericType> { 
    constructor(private argumentName: GenericType) {}
    
    someMethod(): GenericType {
        return this.argumentName
    }
}

// instantiate the class
const numberObject = new someClass<number>(123);
console.log(numberObject.someMethod()); // 123

// instantiate another object from the same class
const stringObject = new someClass<string>("some string");
console.log(stringObject.someMethod()); // "some string"

```

... except the convention (not the rule) in TS is to name Generics with a single character `T`, and if there are multiple they simply go up the alphabet

```typescript
class someClass<T, U> { 
    foo: U

    constructor(private argumentName: T) {}
    
    someMethod(): T {
        return this.argumentName
    }
}

// instantiate the class
const fooObject = new someClass<string, number>("some string");
fooObject.foo = 123;
console.log(fooObject.foo); // 123
console.log(fooObject.someMethod()); // "some string"

// instantiate another object from the same class
const barObject = new someClass<string, boolean>("some string");
barObject.foo = true;
console.log(barObject.foo); // true
console.log(barObject.someMethod()); // "some string"
```

![image](https://user-images.githubusercontent.com/187608/200898869-a02c91d0-a8c6-4dc6-92f6-4ce233172f40.png)

![image](https://user-images.githubusercontent.com/187608/200898932-44777d89-169b-41c6-9019-1e0d424df17c.png)

![image](https://user-images.githubusercontent.com/187608/200899366-c9ea2468-61dd-47b6-893c-d75ab8be2af2.png)

![image](https://user-images.githubusercontent.com/187608/200899439-611ffae3-99cb-4c58-8097-9705c16b1440.png)


## Resources

Section 11 - Video 118. Variable Types with Generics has a beautiful explanation in helping to understand the concept of Generics, by comparing it to how we use arguments and variables in functions.
