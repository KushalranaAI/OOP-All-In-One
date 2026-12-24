---
title: Arrays, objects, Map and Set
order: 4
summary: Array methods, object literals, destructuring and spread, and the Map/Set collections.
---

One variable per value stops working when a program handles a hundred scores, or a record with a dozen fields. JavaScript groups values in four structures: an **array** for an ordered list, an **object** for a record with named fields, a `Map` for lookups by key and a `Set` for unique values. All four are objects, so all four are shared by reference, and the last part of this lesson shows what that costs.

## Arrays

An array is an ordered list whose items are numbered from 0, and its `length` property is the number of items. Reading a position that does not exist, such as `scores[5]` on a three-item array, gives `undefined`; no error is raised. `at(-1)` reads from the end. Array methods fall into two groups, and you need to know which group a method is in. `push` and `sort` **mutate**: they change the array you call them on. `slice`, `map`, `filter` and the spread `[...scores]` leave the original alone and return a new array.

`sort` has a second trap. Called with no argument, it converts the items to strings and orders those, so `[10, 9, 1].sort()` gives `[1, 10, 9]`. For numbers, always pass a comparison function: `(a, b) => a - b` for ascending order, `(a, b) => b - a` for descending. `includes` answers whether a value is present, `indexOf` gives its position or -1, and `find` returns the first item for which a test function returns true.

```javascript
const scores = [72, 90, 85];
scores.push(60);
const sorted = [...scores].sort((a, b) => b - a);       // copy, then sort (sort mutates!)
console.log(sorted, sorted[0], sorted.at(-1), sorted.slice(1, 3));
console.log(scores.includes(90), scores.indexOf(85), scores.find((s) => s > 80));
```

After `push`, `scores` is `[72, 90, 85, 60]`. The spread copies it, and the copy is sorted to `[90, 85, 72, 60]`, so the first line prints that array, then `90`, `60` and the slice `[ 85, 72 ]` (positions 1 and 2; the end position is excluded). `scores` kept its original order, so the second line prints `true 2 90`: 85 sits at position 2, and 90 is the first score above 80.

## Objects

An **object** is a collection of **properties**, each a key with a value. An object literal `{ title: "Clean Code", year: 2008 }` creates one. You read a property with a dot, `book.title`, or with brackets and a string, `book["title"]`, which is the form to use when the key is in a variable. Assigning to a property that does not exist creates it, and reading one that does not exist gives `undefined`. Keys are strings (or symbols, a special case you will rarely need): a number used as a key is converted, so `obj[1]` and `obj["1"]` are the same property.

**Destructuring** unpacks properties into variables of the same name, and the **spread** `{ ...book, year: 2009 }` builds a new object from the properties of an old one, with later entries overriding earlier ones. A property whose value is a function is a **method**, and inside a method called as `counter.increment()`, the keyword `this` refers to `counter`. An object that carries its own data and behaviour is already most of the idea of object-oriented programming; a class, in chapter 2, is a way to produce many such objects with the same shape. `JSON.stringify` turns an object into text and `JSON.parse` turns such text back into an object.

```javascript
// Object literal: string keys -> values
const book = { title: "Clean Code", year: 2008, tags: ["craft"] };
book.pages = 464;
const { title, year } = book;                          // destructuring
console.log(title, year, Object.keys(book));
const updated = { ...book, year: 2009 };               // spread: copy + override
console.log(updated.year, book.year);

// Shorthand methods - objects can carry behaviour
const counter = {
  count: 0,
  increment() {
    this.count += 1;
    return this.count;
  },
};
counter.increment();
console.log("count:", counter.increment());

console.log(JSON.stringify(book), JSON.parse('{"a": [1, 2]}').a);
```

`Object.keys(book)` lists `title`, `year`, `tags` and the added `pages`, in the order they were created. `updated.year` is 2009 while `book.year` is still 2008, because the spread made a new object. The two calls of `increment` raise `count` to 1 and then 2, so the program prints `count: 2`.

## Map and Set

A `Map` stores key-value pairs like an object, with three differences. Its keys can be of any type and are not converted, so the number 1 and the string `"1"` are two separate keys. It reports its size directly with `.size`. And it is iterable, yielding `[key, value]` pairs in insertion order, so it works with `for...of`. Use a plain object for a record whose field names you know while writing the code, and a `Map` for a lookup table whose keys arrive at run time, such as user ids.

A `Set` holds each value at most once. Adding a value that is already present does nothing, and `has` answers a membership question without scanning, where `array.includes` checks the items one by one. Passing an array to `new Set(...)` and spreading the result back is the shortest way to remove duplicates.

```javascript
// Map: any key type, keeps insertion order
const stock = new Map([["apple", 5], ["kiwi", 0]]);
stock.set("fig", 12);
for (const [item, qty] of stock) console.log(`  ${item.padEnd(6)}${qty}`);

// Set: unique values
const tags = new Set(["js", "oop", "js"]);
console.log(tags.size, tags.has("oop"), [...tags]);
```

The loop prints the three stock lines in insertion order. The set was given `"js"` twice and holds it once, so the last line prints `2 true [ 'js', 'oop' ]`.

## References and copies

A variable holds a reference to an object, not the object, and passing an object to a function passes that reference. The function and its caller then work on one object, so a function that receives `book` and sets `book.year` has changed the caller's book. This is efficient, since nothing is copied, and it is the behaviour you want from methods. It becomes a bug when a function quietly edits data that another part of the program assumed was stable.

Copying needs care, because the spread copies one level only. In `const copy = { ...book }`, `copy` is a new object, but `copy.tags` and `book.tags` are the same array, and `copy.tags.push("x")` changes both. This is a **shallow copy**. `structuredClone(book)` makes a **deep copy**, duplicating nested objects and arrays as well. It costs time proportional to the size of the data and cannot copy functions, so use it when you need full independence and a spread when one level is enough.

## Errors you will hit first

Because a missing property reads as `undefined` instead of failing, the error appears one step later, when you use that `undefined`. The first message below came from `book.author.name` on a book with no `author`. Read it from the right: the property being read was `name`, and the thing it was read from was `undefined`, so the missing piece is whatever stands before `.name`. Write `book.author?.name` when the property may be absent.

The second message means the value is not the type you assumed: `map` exists on arrays, and `scores` was a plain object. The third comes from `JSON.parse` when the text is not valid JSON. JSON requires double quotes around every key and string, so `{a: 1}` and `{'a': 1}` are both rejected, with a message like the one shown.

```text
TypeError: Cannot read properties of undefined (reading 'name')
TypeError: scores.map is not a function
SyntaxError: Expected property name or '}' in JSON at position 1 (line 1 column 2)
```
