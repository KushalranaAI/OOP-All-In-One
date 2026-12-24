---
title: Strings and errors
order: 5
summary: String methods, template literals, and throwing/catching errors - including custom Error classes.
---

Input reaches a program as text, and text from outside is where programs fail: a field is blank, a number has a letter in it. This lesson covers the string methods that clean text up, and then **errors**: how JavaScript reports a failure with `throw`, how a caller handles it with `try` and `catch`, and how to define error types of your own.

## Strings

A string is an immutable sequence of characters. No method changes a string in place: `trim`, `toLowerCase`, `replaceAll` and the rest return a new string and leave the original untouched, so the result must be stored or used. `s[0]` reads the first character, and assigning to it does nothing in ordinary code and throws a `TypeError` in strict mode. `length` counts 16-bit units, not visible characters: letters of most alphabets count as 1 each, while characters outside that range, which include most emoji, count as 2.

Three methods handle most input. `trim()` removes whitespace from both ends. `split(" ")` cuts the string into an array at every occurrence of the separator, and `join("-")` is the reverse, called on the array. Numbers are turned into text with methods on the number: `toFixed(2)` rounds to 2 decimal places and returns a string, not a number, and `toLocaleString("en-US")` inserts thousands separators. `padStart(6)` pads a string on the left to a width of 6, which right-aligns columns.

```javascript
const s = "  Object Oriented Programming  ";
const clean = s.trim();
console.log(clean.toLowerCase(), "|", clean.split(" "), "|", clean.split(" ").join("-"));
console.log(clean.startsWith("Object"), clean.includes("Oriented"), clean.replaceAll("o", "0"));
console.log((3.14159).toFixed(2), String(42).padStart(6), (1234567).toLocaleString("en-US"));
```

`clean` is `"Object Oriented Programming"`. Splitting on a space gives `[ 'Object', 'Oriented', 'Programming' ]` and joining gives `Object-Oriented-Programming`. `replaceAll("o", "0")` returns `Object Oriented Pr0gramming`: matching is case-sensitive, and the only lower-case `o` is in the last word. The final line prints `3.14`, then `42` padded to six columns, then `1,234,567`.

## Throwing and catching

`throw` takes a value, by convention an `Error` object, and stops the current function at that line. The engine then walks back through the chain of callers, abandoning each one where it stood, until it finds a `try` block that was running when the failure happened. That block's `catch` clause receives the thrown value, runs, and the program continues after the `try` statement. If no `try` is found, Node prints the error with its **stack trace** (the list of calls that were in progress) and the process ends with exit code 1. A `finally` block runs in every case, thrown or not, and is the place for clean-up.

This separates the code that detects a problem from the code that knows what to do about it. `parseAge` below can tell the input is bad; only its caller knows whether to ask again or skip the record. The checks have to be explicit, because JavaScript's own conversions do not throw: `Number("abc")` quietly returns `NaN`. The built-in error classes say what kind of failure occurred: `TypeError` for a value of the wrong kind, `RangeError` for a number outside the allowed range. Unlike Python and C++, a `try` has one `catch` clause and it catches everything, so test the error inside it and re-throw what you cannot handle.

```javascript
function parseAge(text) {
  const age = Number(text);
  if (Number.isNaN(age)) throw new TypeError(`not a number: ${text}`);
  if (age < 0) throw new RangeError(`age can't be negative: ${age}`);
  return age;
}

for (const raw of ["36", "-1", "abc"]) {
  try {
    console.log("parsed", parseAge(raw));
  } catch (error) {
    console.log(`${error.name}: ${error.message}`);
  } finally {
    // always runs
  }
}
```

Follow the three inputs. `"36"` converts to 36, passes both checks, and the loop prints `parsed 36`. `"-1"` converts to -1 and fails the second check, so the `catch` block prints `RangeError: age can't be negative: -1`. `"abc"` converts to `NaN`, the first check throws, and the output is `TypeError: not a number: abc`. In both failing cases the `console.log("parsed", ...)` call never happens, because the throw left `parseAge` before it returned a value.

## Your own error classes

An error is an object with three standard properties: `name` (the kind), `message` (the description) and `stack` (the stack trace, captured when the object is created). You may `throw` any value, including a plain string, but a string has no `stack`, so a thrown string tells you nothing about where it came from. Always throw `Error` objects or instances of a subclass.

Defining a subclass lets a caller recognise your failure with `instanceof` and lets the error carry data. `class InsufficientFunds extends Error` makes every instance also an `Error`. The `constructor` runs when you write `new InsufficientFunds(12.5)`; its call to `super(...)` runs the `Error` constructor, which stores the message and captures the stack. A subclass inherits the name `"Error"`, so set `this.name` yourself, or logs will not show which class was thrown. Chapters 2 and 6 explain `constructor`, `extends` and `super` in full.

```javascript
class InsufficientFunds extends Error {
  constructor(needed) {
    super(`need ${needed.toFixed(2)} more`);
    this.name = "InsufficientFunds";
    this.needed = needed;
  }
}
try {
  throw new InsufficientFunds(12.5);
} catch (e) {
  console.log(e instanceof InsufficientFunds, e instanceof Error, e.message, e.needed);
}
```

The program prints `true true need 12.50 more 12.5`. Both `instanceof` tests pass, the message came from `super`, and the handler reads the number from `e.needed` without parsing the message text.

## Reading a stack trace

An uncaught error prints the line that threw, the error's name and message, and then one `at` line per function that was in progress, innermost first. Read the name and message, then go down the `at` lines until you reach the first one in a file you wrote; `file:line:column` tells you where to look. Lines that mention `node:internal` belong to Node itself; skip them when reading, and note that they are left out of the example below.

The trace below comes from a script `ages.js` in which `load` maps `parseAge` over an array and one item is `"abc"`. The throw is on line 3, but the bad data entered through the call on line 9.

```text
ages.js:3
  if (Number.isNaN(age)) throw new TypeError(`not a number: ${text}`);
                         ^

TypeError: not a number: abc
    at parseAge (ages.js:3:32)
    at Array.map (<anonymous>)
    at load (ages.js:7:15)
    at Object.<anonymous> (ages.js:9:1)
```

Two more messages are common with strings. `TypeError: "abc".toUppercase is not a function` is a misspelt method name: the property does not exist, reading it gave `undefined`, and `undefined` was called. Method names are case-sensitive, and the real one is `toUpperCase`. `TypeError: Cannot read properties of null (reading 'trim')` means the variable held `null`, not a string; check where the value came from before blaming the method.

## In production

Node attaches a `code` property to the errors its own modules produce, such as `ENOENT` when a file does not exist, and the Node.js documentation states that `error.code` is the most stable way to identify an error, while message strings may change between versions. Code that tests `error.message.includes("no such file")` can break on an upgrade; code that tests `error.code === "ENOENT"` does not. Follow the same design in your own classes: give callers a class to test with `instanceof` or a property to compare, and treat the message as text for people.
