### Constructors and garbage collection

```js
class Resource {
  constructor(name) {
    this.name = name;
    console.log("open", name);
  }
  close() {
    console.log("close", this.name);
  }
}
```

JavaScript has no destructors. Memory is reclaimed by the garbage collector some time after an object becomes unreachable from the roots, and the language gives you no way to know or control when. A method such as `close()` is an ordinary method that somebody has to call.

### Deterministic clean-up is your job

```js
const r = new Resource("db");
try {
  // use r
} finally {
  r.close();                 // runs even if an exception was thrown
}
```

A `finally` block runs when the `try` block is left by any route: reaching its end, a `return`, or a thrown error. Recent runtimes, including Node 24, add explicit resource management. A class defines a `[Symbol.dispose]()` method, and a declaration written `using r = new Resource("db");` calls that method when the enclosing block ends.

### Copies

```js
const shallow = { ...original };            // new object, same nested objects
const deep = structuredClone(original);     // deep copy of plain data
```

`structuredClone` copies data, not behaviour. The result of cloning a class instance is a plain object without the class's methods, and an object that contains a function makes it throw a `DataCloneError`.

### Trace the example

`withConnection("A", ...)` builds the connection, which prints `connect A`, runs the callback, which prints `  using A`, and then the `finally` block calls `close()`, which prints `disconnect A`.

In the second call the callback throws. The `finally` block still runs before the error leaves `withConnection`, so `disconnect B` is printed first, and then the outer `catch` prints `  error handled`. The helper function plays the role of Python's `with`.

For the copies, `alias` holds the same reference as `team`. `{ ...team }` is a new object, but its `players` property refers to the same array. `structuredClone(team)` has its own array. After `team.players.push("Grace")`, the alias and the shallow copy both show three names and the deep copy shows two.

### Memory-leak patterns

An object stays alive as long as something reachable refers to it: an event listener that was never removed, a `Map` used as a cache that only grows, a closure held by a timer. `WeakMap` and `WeakRef` refer to objects without keeping them alive, which makes them the right tools for caches keyed by objects.
