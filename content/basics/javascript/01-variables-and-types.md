---
title: Running JavaScript, variables and types
order: 1
summary: Running JS with Node.js or a browser, let vs const, primitive types and objects, and typeof.
---

A JavaScript file is text, and it does nothing until an engine reads it and carries out its instructions. This lesson covers what you need before any object-oriented code makes sense: where JavaScript runs, how `let` and `const` attach names to values, which types exist, and why two variables can refer to one object.

## Where JavaScript runs

JavaScript is executed by an **engine**, a program that reads source code and runs it. Every browser contains one, and **Node.js** packages the engine from Chrome (V8) as a command-line program, so the same language runs outside a browser. In a browser you open the developer console with F12, or load a file with `<script src="app.js">`. With Node you save `app.js` and run `node app.js`. The Run buttons in this course use Node.

The engine first reads the whole file and checks its grammar. A mistake in the grammar, a **syntax error**, stops everything before the first line runs. If the file is valid, the engine executes its **statements** (the individual instructions) from top to bottom. Other mistakes are found only when execution reaches them, so the lines above a failing line have already run. `console.log(...)` prints its arguments; nothing appears on screen unless you call it.

```javascript
console.log("Hello, OOP!");
const name = "Ada";
let age = 36;
age += 1;
console.log(`${name} is ${age} years old`);   // template literal
```

The text between backticks is a **template literal**: the engine replaces each `${...}` with the value of the expression inside, so the last line prints `Ada is 37 years old`. `age += 1` is short for `age = age + 1`.

## let, const (and why not var)

A **variable** is a name bound to a value. `const` creates a binding that can never be pointed at another value; `let` creates one that can. Both are **block-scoped**: the name exists only between the nearest enclosing pair of braces, and using it above its declaration is an error. Declare with `const` by default and switch to `let` only when you reassign, as with `age` above. A reader then knows that every `const` name means the same thing from its declaration to the end of its block.

`const` protects the binding, not the value. `const list = []; list.push(1)` is allowed, because the name `list` still refers to the same array; the array itself changed. The older keyword `var` is scoped to the whole function instead of the block, and a `var` name used before its declaration evaluates to `undefined` instead of failing, so typos and ordering mistakes pass silently. You will see `var` in old code. Do not write it in new code.

## Types

JavaScript has seven **primitive** types, whose values are immutable: `number`, `bigint`, `string`, `boolean`, `undefined`, `null` and `symbol`. Everything else is an **object**: arrays, functions, dates and the instances of your own classes. The `typeof` operator reports the type as a string, with two historical quirks: `typeof null` is `"object"`, and `typeof` an array is also `"object"`, so use `Array.isArray(x)` to detect arrays. `undefined` is what you get from a variable that was declared and not assigned, or from a property that does not exist. `null` is a value you assign on purpose to mean "nothing here".

Every `number` is a 64-bit floating-point value; there is no separate integer type. Whole numbers are exact up to 9,007,199,254,740,991 (`Number.MAX_SAFE_INTEGER`), and fractions are binary approximations, so `0.1 + 0.2` is `0.30000000000000004`. `bigint` values, written with an `n` suffix, hold integers of any size. The rule that causes the most bugs is **type coercion**: when an operator receives mixed types, the engine converts one side instead of failing. `+` with a string on either side joins text, so `"12" + 1` is `"121"`, while `-` only works on numbers, so `"12" - 1` is `11`.

```javascript
const values = [42, 3.14, true, "hi", null, undefined, 10n, Symbol("id"), [1, 2], { a: 1 }, () => 1];
for (const v of values) {
  console.log(String(v).padEnd(12), typeof v);
}
console.log(7 / 2, Math.floor(7 / 2), 7 % 2, 2 ** 10);
console.log(Number("12") + 1, "12" + 1, parseFloat("2.5kg"));
```

The loop prints each value next to its type; look for the two quirks, `null` and `[1, 2]`, which both report `object`, and for the arrow function at the end, which reports `function`. The next line prints `3.5 3 1 1024`: division always produces a fraction when there is one, and `Math.floor` rounds down. The last line prints `13 121 2.5`. `Number("12")` converts the whole string or gives `NaN` ("not a number") when it cannot, while `parseFloat` reads as far as it can and ignores the rest. Convert input with `Number(...)` before doing arithmetic on it.

## Variables hold references to objects

A variable never contains an object. It contains a **reference**, the location of the object in memory. `const b = a` copies the reference, so `a` and `b` are two names for one array, and a change made through either name is visible through the other. Primitives cannot show this effect, because they are immutable: `age += 1` does not alter the number 36, it binds `age` to a different number.

The comparison `a === b` on two objects asks whether both sides refer to the same object, not whether the contents are equal, so `[1] === [1]` is `false`. To get an independent array you must copy it. The spread syntax `[...a]` creates a new array with the same items. The copy is **shallow**: the new array has its own slots, but if an item is itself an object, both arrays refer to that same inner object.

```javascript
const a = [1, 2, 3];
const b = a;               // same array
b.push(4);
console.log(a, a === b);
const c = [...a];          // a shallow copy
c.push(5);
console.log(a, c);
```

After line 2 there is one array with two names. `b.push(4)` changes that array, so the first print shows `[ 1, 2, 3, 4 ] true`. `c` is a second array, so pushing 5 onto it leaves `a` alone and the last line prints `[ 1, 2, 3, 4 ] [ 1, 2, 3, 4, 5 ]`. Instances of your own classes follow the same rule, which is why passing an object to a function lets the function change it.

## Errors you will hit first

When a statement fails at run time, Node prints the file and line, the line itself with a `^` under the failing spot, and then the error's type and message. Read the type first. A `ReferenceError` is about a name: it does not exist, or it exists and is not ready. A `TypeError` is about a value that cannot do what you asked of it.

The first message below comes from a typo, `agee` for `age`. The second comes from reassigning a `const`; if the value must change, declare it with `let`. The third comes from using a `let` or `const` name on a line above its declaration, inside the same block. The fourth is the first error most people meet with objects: the variable held `undefined`, and you asked it for a property.

```text
ReferenceError: agee is not defined
TypeError: Assignment to constant variable.
ReferenceError: Cannot access 'x' before initialization
TypeError: Cannot read properties of undefined (reading 'name')
```

Coercion bugs print no message at all. A total that shows `"1005"` instead of `105` means one operand of `+` was still a string.
