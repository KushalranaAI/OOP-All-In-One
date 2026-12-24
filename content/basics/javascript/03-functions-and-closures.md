---
title: Functions and closures
order: 3
summary: Function declarations, arrow functions, default and rest parameters, higher-order functions and closures.
---

Code that is needed in five places and written five times has to be fixed five times. A **function** is a named block of code that receives inputs, runs, and hands back one result. In JavaScript a function is also a value that can be stored and passed around, and it remembers the variables that were in reach where it was created. Those two properties are what methods and classes are built from.

## Declaring and calling

A **function declaration**, `function greet(name) { ... }`, creates a function and binds its name for the whole enclosing scope, so the function can be called from lines above the declaration. An **arrow function**, `(x) => x * x`, is an expression that produces a function value, which you normally store in a `const`; it exists only after that line has run. The names in the parentheses are **parameters**, and the values supplied in a call are **arguments**. Each call creates a fresh set of local variables, binds the parameters to the arguments, and runs the body until `return`, whose value becomes the value of the call.

JavaScript does not check the number of arguments. A missing argument leaves its parameter `undefined`, and extra arguments are ignored, so `greet()` returns `"Hello, undefined!"` with no error. A **default parameter**, `greeting = "Hello"`, supplies a value when the argument is missing or `undefined`. A **rest parameter**, `...prices`, collects all remaining arguments into an array. A function that finishes without `return` evaluates to `undefined`. An arrow function with a bare expression after `=>` returns that expression; with braces after `=>` it needs an explicit `return` like any other function.

```javascript
function greet(name, greeting = "Hello") {
  return `${greeting}, ${name}!`;
}
const square = (x) => x * x;                       // arrow function
const total = (...prices) => prices.reduce((sum, p) => sum + p, 0);   // rest parameter

console.log(greet("Ada"), greet("Bob", "Hi"));
console.log(square(4), total(10, 20, 5));

function minMax(numbers) {
  return [Math.min(...numbers), Math.max(...numbers)];  // spread an array into arguments
}
const [low, high] = minMax([4, 1, 9]);                 // destructuring
console.log(low, high);
```

Trace `total(10, 20, 5)`. The rest parameter makes `prices` the array `[10, 20, 5]`. `reduce` starts `sum` at 0 and calls the inner function once per item: 0 + 10 is 10, 10 + 20 is 30, 30 + 5 is 35. `minMax([4, 1, 9])` uses the **spread** syntax `...numbers` to pass the array's items as separate arguments and returns the array `[1, 9]`, which **destructuring** unpacks into `low = 1` and `high = 9`.

## Functions are values

A function is an object, so its name can be passed to another function, stored in an array or returned, and none of that calls it: `shout` is the function, `shout("hey")` is a call. A function that receives or returns another function is a **higher-order function**. `sort` takes a comparison function and calls it with pairs of items; a negative result puts the first item earlier. `map` returns a new array holding the result of calling a function on every item, and `filter` returns a new array of the items for which the function returned a truthy value.

A **closure** is a function together with the variables of the scope in which it was created. Follow `makeCounter()`: the call creates a local variable `count` set to 0, creates an arrow function that uses `count`, and returns that function. The local variables of a finished call are normally discarded, but the returned function still refers to `count`, so the engine keeps that variable alive. Nothing outside can read or change `count` except through the function. Each call of `makeCounter()` creates a separate `count`, so two counters do not affect each other.

```javascript
const shout = (text) => text.toUpperCase() + "!";
const apply = (fn, value) => fn(value);
console.log(apply(shout, "hey"));
console.log(["kiwi", "fig", "banana"].sort((a, b) => a.length - b.length));
console.log([1, 2, 3].map((x) => x * 10).filter((x) => x > 10));

function makeCounter() {
  let count = 0;                // private to the closure
  return () => ++count;
}
const counter = makeCounter();
counter();
counter();
console.log("counter:", counter());
```

The sort orders the words by length, `[ 'fig', 'kiwi', 'banana' ]`. `map` turns `[1, 2, 3]` into `[10, 20, 30]`, and `filter` keeps `[ 20, 30 ]`. The three calls of `counter()` return 1, 2 and 3, so the last line prints `counter: 3`. Before `class` existed, closures were how JavaScript code kept state private, and every callback you pass to a timer or an event handler is a closure. The cost is memory: a captured variable lives as long as any function that uses it, so a long-lived callback that captures a large array keeps the whole array in memory.

## Arrow functions vs `function`

The two forms differ in how they treat **`this`**, a keyword that refers to the object a function is working on. A regular function receives `this` from the way it is called. In `counter.increment()`, the object before the dot becomes `this` for that call. If you copy the function into a variable and call it with no object in front, `this` is `undefined` in strict mode, which is the mode of every class body and every module.

An arrow function has no `this` of its own. Inside an arrow function, `this` means whatever it meant in the surrounding code at the place where the arrow was written, and no style of call changes that. The practical rule follows from the two definitions: write the methods of objects and classes as regular functions, so that they receive the object they are called on, and write callbacks inside those methods as arrow functions, so that they keep the method's `this`. Chapter 3 works through this with real classes.

## Errors you will hit first

Calling something that is not a function is the commonest failure, and the message names the expression you tried to call. It usually means a misspelt method name, which evaluates to `undefined`, or a variable that was overwritten with another value. The first message below came from calling a variable that held the number 5.

The second message comes from calling an arrow function stored in a `const` on a line above its definition; a function declaration would have worked there. The third is the `this` rule in action: a method was detached from its object and called alone, so `this` was `undefined` when the body tried to read `this.count`.

```text
TypeError: f is not a function
ReferenceError: Cannot access 'later' before initialization
TypeError: Cannot read properties of undefined (reading 'count')
```

Two mistakes raise no error. `const sq = (x) => { x * x };` returns `undefined`, because braces start a body and the body has no `return`. And a call with too few arguments runs with `undefined` in the missing slots, which usually shows up later as `NaN` in arithmetic or the text `undefined` inside a string.
