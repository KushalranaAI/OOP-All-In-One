### `extends` and `super`

```js
class Animal {
  constructor(name) {
    this.name = name;
  }
  speak() {
    return "...";
  }
  describe() {
    return `${this.name} says ${this.speak()}`;    // calls the overriding method
  }
}

class Dog extends Animal {
  constructor(name, breed) {
    super(name);              // must come before any use of `this`
    this.breed = breed;
  }
  speak() {
    return "Woof";
  }
  describe() {
    return super.describe() + " (a " + this.breed + ")";   // extend the parent's method
  }
}
```

`super` has two forms. `super(name)` in a constructor runs the parent's constructor, and it is the parent's constructor that creates the object, which is why `this` cannot be used before it. `super.describe()` in a method calls the parent's version of that method with the same `this`. A subclass that defines no constructor gets one that passes all its arguments to `super`.

### Two prototype chains

`extends` sets up two links. `Dog.prototype` has `Animal.prototype` as its prototype, so instances of `Dog` find `Animal`'s methods. `Dog` itself has `Animal` as its prototype, so static methods are inherited as well.

### One parent only

A class can extend one class. To share behaviour across unrelated classes, use a mixin, a function that takes a class and returns a subclass of it:

```js
const Serializable = (Base) => class extends Base {
  toJSON() { return { ...this }; }
};
class SmartDog extends Serializable(Dog) {}
```

Built-in classes can be extended too: `class ValidationError extends Error {}`.

### Trace the example

The loop calls `describe()` on three objects. For the `Animal`, both `describe` and `speak` are found on `Animal.prototype`: `Generic says ...`. For the `Dog`, `describe` is found on `Dog.prototype`; `super.describe()` runs the `Animal` version with `this` still the dog, so `this.speak()` finds `Dog`'s `speak`, and the result is `Rex says Woof (a beagle)`. `Puppy` has only `speak`, so `describe` comes from `Dog`, and the output is `Bit says Yip (a corgi)`.

The next line walks the links with `Object.getPrototypeOf` and prints the constructor name at each stop: `Puppy`, `Dog`, `Animal`, `Object`. After `Object.prototype` the link is `null` and the loop ends.

`Dog.create("Static")` calls a static method defined on `Animal`. It is found through the second chain, and inside it `this` is `Dog`, so `new this(name)` builds a `Dog` with the default breed: `Static says Woof (a mixed)`.

The last block defines a class whose constructor assigns `this.x` before calling `super`. Node throws `ReferenceError: Must call super constructor in derived class before accessing 'this' or returning from derived constructor`, and the example prints the error's class name.
