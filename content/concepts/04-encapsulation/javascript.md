### `#private` fields and methods (ES2022)

```js
class Account {
  #balance = 0;                       // private: only code inside this class body can touch it
  #history = [];

  constructor(owner) {
    this.owner = owner;               // public
  }
  get balance() {                     // read-only from outside (no setter)
    return this.#balance;
  }
  deposit(amount) {
    if (amount <= 0) throw new RangeError("deposit must be positive");
    this.#balance += amount;
    this.#log(`deposit ${amount}`);
  }
  #log(line) {                        // private method
    this.#history.push(line);
  }
}
```

A private field must be declared at the top of the class body before it is used; you cannot add one to an object later. Fields and methods can both be private. The expression `#balance in obj` asks whether `obj` has that private field, which is a reliable test that an object was built by this class.

### Before `#`: closures

Older code gets privacy from a **closure**: a function that keeps access to the variables of the function it was created in. The variable `count` below is reachable only through the two methods that were created next to it.

```js
function makeCounter() {
  let count = 0;                      // not reachable from outside
  return { increment: () => ++count, get value() { return count; } };
}
```

You will also see `_name` used as a convention for "internal", as in Python. It is not enforced.

### Trace the example

`new Savings("Ada")` runs the `Account` constructor, which creates the private fields `#balance = 0` and `#history = []` and the public property `owner`. `acct.deposit(100)` passes the check and raises `#balance` to `100`, so the getter prints `balance: 100`.

`acct.balance = 1_000_000` assigns to a property that has a getter and no setter. In this script the assignment is ignored without any message, and the next line prints `still: 100`. In **strict mode**, which applies inside every class body and every module, the same line throws `TypeError: Cannot set property balance of #<Account> which has only a getter`. Silent failure is the worse of the two, which is one reason to write modules.

`acct.deposit(-5)` throws a `RangeError` before the balance changes. `JSON.stringify(acct)` prints `{"owner":"Ada"}`: private fields are not properties, so they are left out. `Account.isAccount(acct)` is `true` and `Account.isAccount({ owner: "fake" })` is `false`, because only objects built by the constructor have the `#balance` field.

Enable the commented `peek()` method in `Savings` and the file stops loading, with `SyntaxError: Private field '#balance' must be declared in an enclosing class`. A subclass is outside the braces of `Account`.
