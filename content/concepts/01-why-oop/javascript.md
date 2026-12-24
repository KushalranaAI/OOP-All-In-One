### Objects first, classes later

A JavaScript object is a collection of named properties that can change while the program runs. You can create one with no class at all:

```js
const account = { balance: 100, deposit(amount) { this.balance += amount; } };
account.deposit(50);
```

The `class` keyword, added in the 2015 edition of the language (ES2015), gives the syntax other languages use, but underneath it builds **prototypes**: objects that other objects delegate to when a property is not found on them. Lesson 2 shows exactly how. Functions are objects too, and almost everything a browser gives you (page elements, `fetch` responses, `Map`, `Date`) is an object with methods.

### Trace the example

The program below does the same job twice. Follow the value of the balance.

In the procedural half, `balance` starts at `100`. `withdraw(balance, 30)` returns `70` and the variable takes that value. The next line assigns `-9999`, and nothing objects, because a variable declared with `let` can be reassigned by any code that can see it. The first line printed is `procedural balance: -9999`.

In the object half, `new Account("Ada", 100)` creates an object and runs `constructor` with `this` set to it. The constructor stores a public property `owner = "Ada"` and a private field `#balance = 100`. The `#` is part of the name and makes the field reachable only from code written inside the class body. `acct.withdraw(30)` tests `30 > 100`, false, and lowers `#balance` to `70`. `acct.withdraw(500)` tests `500 > 70`, true, and throws an `Error` before subtracting. The `catch` block prints `refused: insufficient funds`.

The last line reads `acct.balance`. The word `get` in front of that method makes it a **getter**: it runs when the property is read, so the output is `Ada has 70`, and there is no matching setter to write through.

Try adding `acct.#balance = -9999;` at the bottom. Node refuses to run the file at all, with `SyntaxError: Private field '#balance' must be declared in an enclosing class`. The check happens when the file is parsed, before the first line executes.
