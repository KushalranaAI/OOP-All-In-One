### Defining and creating

```js
class Dog {
  constructor(name, age) {
    this.name = name;
    this.age = age;
  }
  bark() {
    return `${this.name} says woof`;
  }
}

const rex = new Dog("Rex", 3);
```

### What `new` does

The `new` operator performs four steps. It creates an empty object. It sets that object's hidden prototype link, written `[[Prototype]]` in the language specification, to `Dog.prototype`. It calls the constructor with `this` set to the new object. Then it returns the object, unless the constructor explicitly returns a different object.

`class Dog` creates a function named `Dog` (`typeof Dog` is `"function"`) and an object, `Dog.prototype`, that holds the methods. A method is stored once there and found by every instance through the prototype link; it is not copied into each object. The same pattern existed before the `class` keyword, and you will still meet it in older code:

```js
function OldDog(name) { this.name = name; }
OldDog.prototype.bark = function () { return this.name + " says woof"; };
```

### Trace the example

`new Dog("Rex", 3)` and `new Dog("Pip", 1)` create two objects. `const alias = rex` creates none: it copies the reference, so `alias` and `rex` identify the same object.

`Object.keys(rex)` prints `[ 'name', 'age' ]`, the properties stored on the object itself, called its own properties. `bark` is missing from that list. `rex.bark === pip.bark` is `true` because both lookups end at the one function on `Dog.prototype`, and `Object.hasOwn(rex, "bark")` is `false` for the same reason. The static field `species` belongs to `Dog` itself and is on neither instance.

`alias.age = 4` changes the shared object, so `rex.age` prints `4`. The last line confirms the link that `new` set up in its second step: `Object.getPrototypeOf(rex) === Dog.prototype` is `true`.

Two limits to remember. `Dog("Rex")` without `new` throws `TypeError: Class constructor Dog cannot be invoked without 'new'`. And `const` stops the variable from being reassigned; the object's properties can still change unless you call `Object.freeze` on it.
