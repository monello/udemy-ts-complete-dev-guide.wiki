## Instance Method Modifiers - `public`, `private` and `protected`
* `public` means it is accessible by anyone from anywhere
* `private` means it is accessible only by methods in the same class
* `private` means it is accessible only by methods in the same class and methods in classes that inherit from this class

Firstly, this is a TypeScript-only feature, JS does not provide this.

Secondly, these modifiers are in no way an implementation of application security! It is an access-management system where Developers can "hide" methods and properties that should not be accessible outside a class for technical reasons.

You might want to restrict access to methods because they need to be called in s specific way and might then rather provide a simpler public method that ensures the private/protected method gets called correctly from within that method.

Another reason to apply private/protected is that you might need a few functions that need to be called in a specific order. You can make all these private and provide a single public method that calls all those other methods in the correct order.