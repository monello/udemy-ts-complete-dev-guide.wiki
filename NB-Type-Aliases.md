## Type Aliases

A Type Alias is what the name says: You can assign another name to an existing type.

You might want to re-use a type like say string multiple times within a specific context in your app.

```typescript
type CarYear = number;
type CarType = string;
type CarModel = string;
type Car = {
    year: CarYear,
    type: CarType,
    model: CarModel;
};
 
const carYear: CarYear = 2001;
const carType: CarType = "Toyota";
const carModel: CarModel = "Corolla";
const car: Car = {
    year: carYear,
    type: carType,
    model: carModel
};
```

It is handy to give Union Types a descriptive name

```typescript
type alphanumeric = string | number;
 
let input: alphanumeric;
input = 100; // valid
input = 'Hi'; // valid
input = false; // Compiler error
```

## Resources
* https://www.typescripttutorial.net/typescript-tutorial/typescript-type-aliases/
* https://www.w3schools.com/typescript/typescript_aliases_and_interfaces.php

