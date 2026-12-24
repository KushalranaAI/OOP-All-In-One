### Strategy, Observer and Factory in JavaScript

```js
// Strategy: functions are values
const pricing = { regular: (t) => t, sale: (t) => t * 0.8 };
const checkout = (total, strategy) => strategy(total);

// Observer: EventTarget works outside the browser page too
class Store extends EventTarget {
  sell(item) {
    this.dispatchEvent(new CustomEvent("sold", { detail: item }));
  }
}
const store = new Store();
store.addEventListener("sold", (e) => console.log("log:", e.detail));

// Factory: a map from names to classes
const shapes = { circle: Circle, square: Square };
const createShape = (kind, ...args) => new shapes[kind](...args);
```

JavaScript passes functions as values, so a strategy with one operation is a function and a table of strategies is an object literal. The Observer pattern is built into the platform twice: `EventTarget`, the class behind `addEventListener` in browsers and also available in Node, and Node's own `EventEmitter`. Classes are values as well, so a factory is a lookup in an object followed by `new`.

### Singletons

An ES module is evaluated once, so `export const config = {...}` gives every importer the same object. Call `Object.freeze` on objects that must not change after creation.

### Trace the example

`bus.subscribe("paid", ...)` is called twice. The first call's return value, `stopReceipts`, is a function that removes that handler again. The second handler pushes into the array `audit`.

The loop pays `50` with each strategy. `Regular` returns `50`. `PercentOff(20)` returns `Math.round(50 * 0.8 * 100) / 100`, which is `40`. Inside `pay`, `publish` calls both handlers before the method returns, so each receipt line is printed before the line with the strategy's name.

`stopReceipts()` then unsubscribes the first handler. The next payment of `10` prints no receipt and still reaches the audit handler, so the array holds three entries: `paid 50`, `paid 40`, `paid 10`. This is the unsubscribe path that every publisher needs.

`createShape("circle", 2)` looks up the class in `registry` and constructs it: the area is `Math.PI * 4` rounded to two decimals, `12.57`. The square's is `4`. `createShape("hexagon", 1)` finds `undefined` and throws an error that lists the known kinds.

The last line freezes an object literal and confirms it with `Object.isFrozen`. A frozen object rejects property changes, without any message in non-strict code and with a `TypeError` in strict mode.
