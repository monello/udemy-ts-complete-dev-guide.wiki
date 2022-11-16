## Branch Name
[stats](https://github.com/monello/udemy-ts-complete-dev-guide/tree/stats)

## Key Commits

Comment | Description | Commit Shortcut
| :--- | :--- | :---:
Use NodeJs `js` module | This commits shows how to set up and use the `fs` module of NodeJS, specifically the need to import **Type Definition** files | [:octocat:](https://github.com/monello/udemy-ts-complete-dev-guide/commit/345e73ff87cd1a7e92feb60b589220eae04bae40) [:octocat:](https://github.com/monello/udemy-ts-complete-dev-guide/commit/148876b2c0235426d06e5301562066cd59d4b6bb) [:octocat:](https://github.com/monello/udemy-ts-complete-dev-guide/commit/fb9adf48d4386b12e5d383e7a85e721c40d51de5)
Enums for Self-documenting code | A few commits showing how and why to use the `enum` type | [:octocat:](https://github.com/monello/udemy-ts-complete-dev-guide/commit/caf2a28ea13c3d0578a4a90dbccc8d6002401463)
TS project setup | This commit shows the setup for this TS project | [:octocat:](https://github.com/monello/udemy-ts-complete-dev-guide/commit/d400f92bbadccffef55588596a099e4433727411)
Using **NodeJS** packages | It turns out that NodeJS does not ship with TS types, we need to also install its **Type Definition** files: `@types/node` | [:octocat:](https://github.com/monello/udemy-ts-complete-dev-guide/commit/345e73ff87cd1a7e92feb60b589220eae04bae40)
`fs.readFileSync()` | This commit show how to read data from a CSV file | [:octocat:](https://github.com/monello/udemy-ts-complete-dev-guide/commit/148876b2c0235426d06e5301562066cd59d4b6bb)
Transform CSV data | Here we see how to take the CSV data from 1 huge string containing all the data from the file into a much more usable two-dimensional array | [:octocat:](https://github.com/monello/udemy-ts-complete-dev-guide/commit/fb9adf48d4386b12e5d383e7a85e721c40d51de5)
using the 2D array | This commit shows how we use the 2D array to loop through the data and do a simple count analysis | [:octocat:](https://github.com/monello/udemy-ts-complete-dev-guide/commit/73f261a23d3855510f2a13cbc2d2802883f841f3)
App Issues | At this stage, we analyse our application, because it feels very limiting and we list 5 issues we can improve on. We also start working on the first issue. | [:octocat:](https://github.com/monello/udemy-ts-complete-dev-guide/commit/caf2a28ea13c3d0578a4a90dbccc8d6002401463)
`enum` | (this is the same commit as above) Here we introduce the `enum` type and show what problems we can solve with them | [:octocat:](https://github.com/monello/udemy-ts-complete-dev-guide/commit/caf2a28ea13c3d0578a4a90dbccc8d6002401463)
Refactor | Here we split some code out into dedicated classes to keep things more structured, logical and easier to maintain | [:octocat:](https://github.com/monello/udemy-ts-complete-dev-guide/commit/f497d21ceb4c4a4263fa05e8fc37cd094f55ae12)
Data Conversions | In this commit we take each field in the rows of the input file and convert them to a more appropriate data type | [:octocat:](https://github.com/monello/udemy-ts-complete-dev-guide/commit/5d1a160869a8501c197dc86aa35d5286478490d5)
`tuple` for type-safety | In this commit, we tighten up the rules around field conversions by using a `tuple` to set up a custom type that we can use to ensure we always use the correct Types in the correct positions for each field in a row of data - Type Safety | [:octocat:](https://github.com/monello/udemy-ts-complete-dev-guide/commit/8b51b778474b1d831fdcfe1d741b7da67afef0c0)