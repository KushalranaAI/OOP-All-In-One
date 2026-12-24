### Abstract classes by convention

JavaScript has no `abstract` keyword. Two patterns stand in for it:

```js
class Shape {
  constructor() {
    if (new.target === Shape) throw new TypeError("Shape is abstract");   // block direct instantiation
  }
  area() {
    throw new Error(`${this.constructor.name} must implement area()`);    // force overriding
  }
  describe() {
    return `${this.constructor.name} with area ${this.area().toFixed(2)}`;
  }
}
```

Inside a constructor, `new.target` is the class that `new` was applied to. It equals `Shape` for `new Shape()` and equals the subclass for `new Square(3)`, so the test blocks the first and allows the second. The throwing `area()` is the second guard: a subclass that does not override it inherits a method that fails with a message naming the class.

### Interfaces are implicit

Any object with a `send(message)` method is a notifier. State the contract in the documentation and check it at the point where the object enters your code:

```js
function alert(notifier) {
  if (typeof notifier?.send !== "function") throw new TypeError("expected a notifier with send()");
  notifier.send("server down");
}
alert({ send: (m) => console.log("sms:", m) });   // a plain object is fine
```

The `?.` operator makes the expression `undefined` instead of throwing when `notifier` is `null` or `undefined`. TypeScript adds `interface` and `abstract class` declarations that are checked at compile time and removed from the JavaScript output.

### Trace the example

The loop runs two functions and prints what each throws. `new Shape()` reaches the constructor with `new.target === Shape` and throws `TypeError: Shape is abstract - extend it`. `new HalfDone()` passes that test, because `new.target` is `HalfDone`, so the object is created. The failure comes one step later: `describe()` calls `this.area()`, which finds the throwing method on `Shape.prototype` and prints `Error: HalfDone must implement area()`. Compare this with Python and C++, which refuse to create the object at all.

`new Square(3).describe()` calls the overridden `area`, gets `9`, and prints `Square with area 9.00`.

The first `OrderService` receives an object literal whose `send` is an arrow function. The constructor's `typeof` check passes, and `placeOrder("book")` prints `  email: order placed: book`. The second receives `fake`, a literal with a `sent` array and a `send` method that pushes into it. After `placeOrder("pen")`, the example prints the array: `[ 'order placed: pen' ]`. Neither notifier has a class.
