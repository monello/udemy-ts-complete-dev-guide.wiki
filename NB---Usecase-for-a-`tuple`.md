## Relevant commit
[feat: s11v114 - describing a full row of data with a tuple](https://github.com/monello/udemy-ts-complete-dev-guide/commit/8b51b778474b1d831fdcfe1d741b7da67afef0c0)

## A `tuple` instead of a "Union Type"

When you want to describe an array-like structure that will always have the same layout a `tuple` might be a good solution.

In the `stats` project, we were reading soccer results between a bunch of teams for an entire season from a CSV file.

Every row in the file had the same layout:

![image](https://user-images.githubusercontent.com/187608/200491840-cabc78f8-ff71-44ba-80a3-d093b9f9e773.png)

Each row contains the data for a single match.
1. Column 1 always describes the Match date and therefore will have a `Date` type
2. Columns 2 & 3 log the Home Team and Away Team for the match respectively. Type: `string`
3. Columns 4 & 5 log the score for each team in the match. Type: `number`
4. Column 6 indicates which team has won or whether it was a draw, with the characters "H", "A" and "D". We created a custom type for this called `MatchResult`
5. Column 7 logs the Umpire/Referee's name. Type: `string`

### Possible Solutions

The INCORRECT thing to annotate the type of an entire row (set of match data) is to annotate this type as an array that returns a Union of all the possible data types we use in each row:

``` typescript
.map((row: string[]): (Date | string | number | MatchResult)[] => {
```

There are at least 2 reasons why this is not ideal:
1. Union types, creates a custom type where only the properties and methods that are common to ALL the types used in the union is available/accessible/useable, all the other types are removed.
    * We would need a lot of extra code to get those properties back: if-statements with Type Guards. 
	* These re-gained properties and methods are then only available inside that if-statement.
	* If you need those properties later again you'd need to apply a type-guard from scratch each time. Clearly not ideal
1. The Union type above describes all possible data types a row can have, but there is no protection given on which data types go in exactly which column/field/value/position in each row.
	* We wouldn't know if another developer adds a `string` where a number should go etc. until runtime
	
Examples of point 1 - showing how properties and methods are stripped to only the common ones:

![image](https://user-images.githubusercontent.com/187608/200481730-66a2ccc0-806b-44b2-afe1-8795326a5c4a.png)
	
The answer is to implement a `tuple` as below.

```typescript
type MatchData = [Date, string, string, number, number, MatchResult, string];
```

And now all properties are preserved per field:

![image](https://user-images.githubusercontent.com/187608/200481758-0c6b14f6-0d92-4d8e-ba85-120355b5b6a0.png)

With the `tuple` we also get type-safety per field, so we cannot accidentally add the wrong type in the wrong position:

![image](https://user-images.githubusercontent.com/187608/200481785-3e71b220-8433-4dbb-b8af-b2323f3f3e2c.png)
