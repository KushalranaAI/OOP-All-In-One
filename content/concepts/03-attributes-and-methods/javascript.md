### Fields, methods and statics

```js
class Counter {
  static total = 0;          // on the class itself: Counter.total
  count = 0;                 // class field: created on every instance
  increment() {              // on Counter.prototype, shared
    this.count++;
    Counter.total++;
  }
  static resetTotal() {      // called as Counter.resetTotal()
    Counter.total = 0;
  }
}
```

Three storage places appear in this class. `count` is an own property of each instance. `increment` is stored once on `Counter.prototype` and found by every instance through its prototype link. `total` and `resetTotal` are properties of `Counter` itself, so an instance cannot see them: write `Counter.total`, not `this.total`.

### `this` is decided by the call, not the definition

A function does not remember which object it was read from. Each call sets `this` again, according to how the call is written.

| Call | `this` |
|---|---|
| `a.increment()` | `a` |
| `const f = a.increment; f()` | `undefined` (class bodies always run in strict mode) |
| `a.increment.bind(a)()` | `a`, fixed for that new function |
| `setTimeout(a.increment, 0)` | not `a`: a `Timeout` object in Node, `window` in a browser |
| `button.addEventListener("click", a.increment)` | the button element |

### Fixes for callbacks

```js
setTimeout(() => a.increment(), 0);       // arrow function: the call inside has a before the dot
class Clicker {
  count = 0;
  handleClick = () => { this.count++; }   // arrow-function field: `this` captured per instance
}
```

An **arrow function** (`() => ...`) has no `this` of its own. It uses the `this` of the code that surrounds it, which makes it right for callbacks and wrong for prototype methods that should be shared.

### Trace the example

`new Temperature(21.5)` runs the constructor: `celsius` is `21.5` and the static `readingsTaken` goes from `0` to `1`. `Temperature.fromFahrenheit(212)` computes `(212 - 32) * 5 / 9 = 100` and calls `new Temperature(100)`, so the counter is `2`. Reading `a.fahrenheit` runs the getter and gives `70.7`.

`const describe = a.describe` copies a reference to the function and nothing else. `describe()` has nothing before the dot, so `this` is `undefined`, and the first thing the body does is read `this.celsius`. Node throws `TypeError: Cannot read properties of undefined (reading 'celsius')`, and the example prints the error's class name: `detached call fails: TypeError`.

`a.describe.bind(a)` returns a new function whose `this` is permanently `a`, so calling it prints `21.5 °C`. The arrow wrapper `() => a.describe()` works for a different reason: the call inside it is written with `a` before the dot.
