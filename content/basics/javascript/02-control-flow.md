---
title: Control flow and equality
order: 2
summary: if/else, switch, the different for loops, while, and why you should use === instead of ==.
---

A program that runs each line once, in order, cannot react to its data. **Control flow** statements decide which lines run and how often: `if` and `switch` choose a branch, and the loops repeat a block. JavaScript adds a complication of its own, two equality operators with different rules, and choosing the wrong one produces bugs that print no error.

## Decisions

An `if` statement evaluates the **condition** in its parentheses and runs the following **block**, the statements between `{` and `}`, only when the condition is true. `else if` conditions are tested in order and the first true one wins; later branches are skipped without being evaluated. `else` runs when none was true. The condition can be any value, because the engine converts it to a boolean. The values that convert to `false` are called **falsy**: `false`, `0` (with `-0` and the bigint `0n`), `""` (the empty string), `null`, `undefined` and `NaN`. Every other value is truthy, including the string `"0"`, an empty array `[]` and an empty object `{}`.

A `switch` statement compares one value against a list of `case` labels using strict equality, jumps to the first match, and then runs every statement below it until it meets `break`. Leaving `break` out does not stop at the next label: execution continues into the following case, which is called **fall-through**. `default` runs when no label matches. The **conditional operator** `condition ? a : b` is an expression that evaluates to `a` or `b`, for the places where a full `if` statement cannot go.

```javascript
const temperature = 23;
if (temperature > 30) {
  console.log("hot");
} else if (temperature > 15) {
  console.log("pleasant");
} else {
  console.log("cold");
}
console.log(temperature > 0 ? "above zero" : "freezing");

const command = "q";
switch (command) {
  case "n":
    console.log("north");
    break;
  case "q":
    console.log("quit");
    break;
  default:
    console.log("unknown");
}
```

With `temperature` at 23, `23 > 30` is false and `23 > 15` is true, so the program prints `pleasant` and never looks at the `else`. The conditional operator then yields `above zero`. In the `switch`, `"q"` does not equal `"n"`, matches the second label, prints `quit`, and `break` leaves the statement.

## Loops

JavaScript has several loops, and each fits one job. The classic `for (let i = 0; i < 3; i++)` has three parts: the first runs once, the condition is tested before every pass, and the third runs after every pass. `for...of` walks the values of an **iterable**, an object that can hand out its items one at a time, such as an array, a string, a `Map` or a `Set`. `for...in` walks the property names of an object, as strings. `array.forEach(fn)` calls a function once per item, passing the item and its index.

Use `for...of` for arrays and `for...in` only for plain objects: on an array, `for...in` yields the indexes as the strings `"0"`, `"1"`, not the items. A `while` loop re-tests its condition before each pass and suits cases where the number of passes is not known in advance. Inside `for` and `while`, `break` leaves the loop and `continue` skips to the next pass. Neither works inside `forEach`, because the body there is a separate function; choose `for...of` when you may need to stop early.

```javascript
for (let i = 0; i < 3; i++) console.log("round", i);
for (const fruit of ["apple", "kiwi"]) console.log("of:", fruit);              // values
for (const key in { a: 1, b: 2 }) console.log("in:", key);                     // keys
["x", "y"].forEach((item, index) => console.log("forEach:", index, item));

let n = 10;
while (n !== 1) {
  n = n % 2 === 0 ? n / 2 : 3 * n + 1;
  if (n === 4) {
    console.log("reached 4");
    break;
  }
}
```

The `while` loop halves `n` when it is even and replaces it with `3n + 1` when it is odd. The values after each pass show why it stops:

| Pass | `n` before | Even? | `n` after | `n === 4`? |
|---|---|---|---|---|
| 1 | 10 | yes | 5 | no |
| 2 | 5 | no | 16 | no |
| 3 | 16 | yes | 8 | no |
| 4 | 8 | yes | 4 | yes: print, `break` |

The loop ends through `break` on the fourth pass, while its own condition `n !== 1` was still true.

## Equality: always use `===`

`==` is **loose equality**: when the two sides have different types, the engine converts them by a fixed table of rules and then compares. The empty string converts to the number 0, so `0 == ""` is true, and `1 == "1"` is true for the same reason. `===` is **strict equality**: values of different types are never equal, and no conversion happens. Strict equality gives the answer a reader expects from looking at the code, so use `===` and `!==` everywhere. The one loose comparison in common use is `x == null`, which is true for both `null` and `undefined` and for nothing else.

Two further rules apply to both operators. Objects, including arrays, are compared by identity: `[1] === [1]` is `false`, because the two literals create two arrays. And `NaN` is not equal to anything, itself included, so test for it with `Number.isNaN(x)`. For values that may be missing, **optional chaining** `user?.name` evaluates to `undefined` when `user` is `null` or `undefined`, where `user.name` would throw. The **nullish coalescing** operator `??` supplies a fallback only for `null` and `undefined`; the older `||` also replaces `0` and `""`, which is wrong when those are valid values.

```javascript
console.log(0 == "", 1 == "1", null == undefined);       // true true true  - loose: converts types
console.log(0 === "", 1 === "1", null === undefined);    // false false false - strict
console.log([1] === [1]);                                // false: different objects
const user = null;
console.log(user?.name ?? "anonymous");                  // optional chaining + nullish coalescing
```

The last line is evaluated in two steps: `user?.name` gives `undefined` because `user` is `null`, and `undefined ?? "anonymous"` gives `anonymous`.

## Errors you will hit first

A missing brace is a syntax error, so the file does not run at all. The engine cannot know where the brace should have been; it reads on, hoping to find it, and reports the problem at the end of the file. When you see the first message below, count the braces in the block you edited last, not at the line number shown.

The second message appears at run time when `for...of` is given something that is not iterable, such as a number; a plain object fails the same way, and the fix is `Object.keys(obj)` or `for...in`. The third appears when a condition was written `if (x = 6)` and `x` is a `const`: a single `=` assigns, it does not compare.

```text
SyntaxError: Unexpected end of input
TypeError: 5 is not iterable
TypeError: Assignment to constant variable.
```

The same typo with a `let` variable prints nothing. `if (x = 0)` stores 0 in `x`, evaluates to 0, which is falsy, and skips the block every time. That is one more reason to declare with `const`. The other silent mistake is a `case` without `break`: with `command` equal to `"n"` and no `break` statements, the `switch` above prints `north`, `quit` and `unknown`.
