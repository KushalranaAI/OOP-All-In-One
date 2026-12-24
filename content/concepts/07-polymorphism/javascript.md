### Dispatch through the prototype chain

```js
class Shape {
  area() { throw new Error("not implemented"); }
}
class Circle extends Shape {
  constructor(r) { super(); this.r = r; }
  area() { return Math.PI * this.r ** 2; }
}
class Square extends Shape {
  constructor(s) { super(); this.s = s; }
  area() { return this.s ** 2; }
}

const shapes = [new Circle(1), new Square(2)];
console.log(shapes.reduce((sum, s) => sum + s.area(), 0));
```

`s.area()` looks for a property named `area` on `s` itself, then on the prototype of `s`, then on that object's prototype, until it finds one or reaches `null`. The first match runs with `this` set to `s`. A subclass method wins over the parent's because `Circle.prototype` is reached before `Shape.prototype`.

### Duck typing, even with plain objects

```js
shapes.push({ area: () => 10 });     // no class at all, and it still works
```

The lookup starts on the object itself, so an object literal with its own `area` function satisfies the loop.

### No overloading

A second method with the same name replaces the first. To accept different kinds of argument, inspect them:

```js
function area(shapeOrWidth, height) {
  return typeof shapeOrWidth === "number" ? shapeOrWidth * height : shapeOrWidth.area();
}
```

### Methods the language calls for you

Built-in operations dispatch to methods with agreed names. A template string calls `toString()`, `JSON.stringify` calls `toJSON()` if it exists, and `for...of` calls the method stored under the key `Symbol.iterator`. Define them and your objects work with the language's own features (lesson 10).

### Trace the example

The array holds a `Circle(1)`, a `Rectangle(2, 3)` and `hexagon`, a plain object. In the loop, `s.area()` finds the method on `Circle.prototype`, then on `Rectangle.prototype`, then on the object itself: `3.142`, `6.000`, `2.598`. The label uses `s.constructor.name` for the class instances and `s.name` for the plain object, whose constructor is `Object`. `reduce` adds the three results: `11.740`.

`` `${new Circle(2)}` `` converts the object to text, which calls `toString()`. `Circle` does not define it, so the `Shape` version runs, and inside it `this.area()` dispatches back to `Circle`: `Circle(area=12.57)`.

`Lazy` extends `Shape` and overrides nothing. `new Lazy().area()` reaches `Shape.prototype.area`, which throws, and the message uses `this.constructor.name` to report the real class: `Lazy must implement area()`.

The last line shows the built-in `+` choosing by operand type: numbers add to `3` and strings join to `ab`. Arrays have no `+` of their own, so the example uses `concat`.
