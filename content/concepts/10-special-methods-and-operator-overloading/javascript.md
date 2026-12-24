### Conversion hooks and well-known symbols

JavaScript does not let a class redefine `+` or `==`. The language does call these methods:

```js
class Money {
  constructor(cents, currency = "USD") {
    this.cents = cents;
    this.currency = currency;
  }
  toString() {                                  // `${m}`, String(m)
    return `${(this.cents / 100).toFixed(2)} ${this.currency}`;
  }
  [Symbol.toPrimitive](hint) {                  // hint is "number", "string" or "default"
    return hint === "number" ? this.cents : this.toString();
  }
  toJSON() {                                    // JSON.stringify(m)
    return { cents: this.cents, currency: this.currency };
  }
  equals(other) {                               // == cannot be overloaded: write a method
    return other instanceof Money && other.cents === this.cents && other.currency === this.currency;
  }
  add(other) {
    return new Money(this.cents + other.cents, this.currency);
  }
}
```

A **symbol** is a unique value that can be used as a property key. The language reserves a few, the well-known symbols, as names for methods it calls itself; using a symbol instead of a string means such a method can never collide with a property you chose. `Symbol.toPrimitive` receives a hint that says which kind of primitive the operation prefers: `"number"` for arithmetic and comparison, `"string"` for template literals, and `"default"` for `+` and `==`.

### Making objects iterable

```js
class Range {
  constructor(start, end) { this.start = start; this.end = end; }
  *[Symbol.iterator]() {                        // a generator method
    for (let i = this.start; i < this.end; i++) yield i;
  }
}
[...new Range(1, 4)];   // [1, 2, 3]
```

`for...of`, the spread syntax and destructuring all call `[Symbol.iterator]()` and pull values from the object it returns. The `*` makes the method a **generator**: each `yield` hands out one value and pauses until the next is requested.

### Trace the example

The template literal converts `coffee` with the hint `"string"`, so `Symbol.toPrimitive` returns `toString()`: `3.50 USD`. `coffee.add(cake)` checks the currencies and returns a new `Money(775)`; `String(...)` prints it as `7.75 USD`.

`+coffee` asks for a number and gets `350`. `coffee < cake` also uses the number hint and compares `350 < 425`: `true`. `new Money(350) == coffee` compares two object references and is `false`; `equals()` compares the fields and is `true`. `JSON.stringify(coffee)` calls `toJSON()` and prints `{"cents":350,"currency":"USD"}`.

`[...wallet]` calls the wallet's generator, which yields each item of the private array. `reduce` adds them with `add`, starting from `new Money(0)`: `8.75 USD`. `sort(Money.compare)` orders by the difference in cents, and `map(String)` converts each to text.

The last call adds USD and EUR, and `add` throws `can't mix USD and EUR`.
