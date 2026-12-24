### Has-a with delegation

```js
class Engine {
  constructor(horsepower) {
    this.horsepower = horsepower;
    this.running = false;
  }
  start() {
    this.running = true;
    return `${this.horsepower}hp engine started`;
  }
}

class Car {
  constructor(model, engine) {     // the part is passed in
    this.model = model;
    this.engine = engine;
  }
  start() {
    return `${this.model}: ${this.engine.start()}`;
  }
}
```

`Car` stores the engine it receives and forwards `start()` to it. Any object with a `start` method works as the engine, including an object literal written in a test.

### Strategies are often functions

```js
class PriceCalculator {
  constructor(discount = (price) => price) {
    this.discount = discount;
  }
  total(price) {
    return this.discount(price);
  }
}
new PriceCalculator((p) => p * 0.7).total(100);   // 70
```

Functions are values in JavaScript, so a behaviour with one operation is passed as a function. A strategy class is worth writing only when the behaviour needs several methods or its own data.

### Composing plain objects

JavaScript can also assemble an object from pieces of behaviour without any class:

```js
const canFly = { fly() { return `${this.name} flies`; } };
const canSwim = { swim() { return `${this.name} swims`; } };
const duck = Object.assign({ name: "Donald" }, canFly, canSwim);
```

`Object.assign` copies the own properties of each source object onto the first argument. The methods become own properties of `duck`, and `this` inside them is `duck` when they are called as `duck.fly()`.

### Trace the example

`mallard` holds a `FlyWithWings` object and an arrow function; `rubber` holds a `CannotFly` object and another arrow function. In the loop, `performFly()` calls `this.flyBehaviour.fly()` on the held object and `quack()` calls the stored function, printing `Mallard flaps its wings and says Quack!` and `Rubber duck can't fly and says Squeak!`.

`rubber.flyBehaviour = new RocketPowered()` replaces one property, and the next `performFly()` on the same object reports the rocket.

`penguin` is built by `Object.assign` from a name and two behaviour objects. `penguin.swim()` and `penguin.dive()` run with `this` set to `penguin`: `Pingu swims | Pingu dives`.

The two `Car` objects receive engines that are object literals with a `start` arrow function. The same class prints `Roadster: 300hp engine started` for one and `Test car: pretend engine started` for the other.
