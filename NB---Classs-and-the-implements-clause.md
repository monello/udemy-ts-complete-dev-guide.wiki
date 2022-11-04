
## [feat: s9v73 - updating interface definitions](https://github.com/monello/udemy-ts-complete-dev-guide/commit/203afa0b8c67f864572d30eb2891fc269a810ea7)

This commit updated the `Mappable` interface (used as a gatekeeper to the `addMarker()` method) by adding a requirement that states: Now all classes that want to be considered a `Mappable` type (in order words be added to the map using the `addMarker()` method of the `CustomMap` class), needs to have a property named `markerContent` that is a `function` that returns a `string`

At first, the 2 calls in the `index.ts` to the `addMarker()` method will both cause TS errors because neither the `User` nor the `Company` objects/classes have a `markerContent` function - so the Mappable gatekeeper can therefore be seen in action as that is what is telling TS to present that error.

So we now have a question to answer: Do both these objects need to be added to the map as markers?
The answer is of course "yes".
If the answer was "No" we would need to remove the relevant call to the `addMarker()` method, but seeing as the answer is "Yes, both the `User` and the `Company` need to be added to the Map as markers", we have to go satisfy the `Mappable` interface and provide a `markerContemt()` method that returns a `string`.

## [feat: s9v74 - optional implements clauses](https://github.com/monello/udemy-ts-complete-dev-guide/commit/f275367775709fba92a57a29d450fa3bb42aa12d)
This commit shows us how handy it can be to make use of the `implements` clause on class definitions.

## Back story

Let's say that we want to change the `Mappable` interface again and this time we want to enforce a new property called "color"

We, therefore, go the the `CustomMap.ts` file and update the `Mappable` interface to now state all calls that want to be `Mappable` (be added to the map via the `addMarker()` method) must now also contain a "color" property that is of type `string`

As soon as we save the file the 2 calls to the `addMarker()` method in the `index.ts` light up with TS errors and this is exactly what we would expect as we JUST told TS that all "Mappable" classes must contain the "color: string" property in order to be passed to the `addMarker()` method.

## The learning point

So even though this is expected behaviour and no doubt a good thing to get these errors in the `index.ts` file it is still not as accurate as TS can be if we play nice with it.

It's great that TS tells us these calls won't work, but it would be even better if TS also lights up ALL classes (inside the actual files where they are declared) that are used as `Mappable` types.

In other words, we can actually make TS point us directly to the classes that are problematic (ie. do not meet the Mappable minimum requirements) instead of just indirectly via the index.ts (the point where they are used).

## The `implements` clause

This commit shows how you can add the implements class to class definitions (see the `User.ts` and `Company.ts`)

This step is optional, so not everybody uses it, but it is most certainly very handy to be pointed to the exact place where the problem lies.

By doing this we are asking TS to please help us make sure this class always complies with the `Mappable` interface and throw an error right here, immediately when it doesn't.

Another probably even bigger benefit is that the `implements` clause also acts as a self-documenting feature that tells other developers what the intent of the class is.

That's pretty much it.
