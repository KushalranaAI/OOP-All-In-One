---
title: SOLID principles and design patterns
order: 11
icon: 🏛️
summary: The rules of thumb (SOLID) and reusable solutions (Strategy, Observer, Factory, Singleton-alternatives) that turn OOP features into maintainable designs.
why: Knowing the syntax of classes is the easy part. Knowing how to split responsibilities between them is what interviews test and what keeps a codebase alive.
compare:
  - ["Strategy", "pass a callable or an object", "virtual interface or `std::function`", "pass a function or an object"]
  - ["Observer", "list of callbacks", "`std::vector<std::function<void(const Event&)>>`", "`EventTarget` / list of callbacks"]
  - ["Factory", "`@classmethod` alternative constructors", "static `create()` returning `std::unique_ptr<Base>`", "`static` methods / plain functions"]
  - ["Singleton (avoid!)", "a module *is* a singleton", "function-local `static` (Meyers singleton)", "an ES module export"]
  - ["Value objects", "`@dataclass(frozen=True)`", "`const` members / immutable class", "`Object.freeze`"]
quiz:
  - q: "A `Report` class loads data, formats HTML *and* emails it. Which SOLID principle does it break?"
    options: ["Liskov substitution", "Single responsibility", "Interface segregation", "Open/closed"]
    answer: 1
    explain: "It has three reasons to change. Split it into a loader, a formatter and a sender."
  - q: "Which pattern lets many objects react when one object changes (e.g. UI updates when data changes)?"
    options: ["Factory", "Observer", "Singleton", "Adapter"]
    answer: 1
    explain: "Observers subscribe to a subject and get notified of events."
  - q: "What does the dependency inversion principle recommend?"
    options: ["Never use dependencies", "High-level code should depend on abstractions, with concrete details injected", "Invert all if statements", "Subclasses should depend on parents"]
    answer: 1
    explain: "e.g. OrderService depends on a Notifier interface; the email/SMS implementation is plugged in from outside."
---

Knowing the syntax of classes does not tell you which classes to write or where one should end and the next begin. Two bodies of advice address that. The **SOLID principles** are five rules for dividing responsibilities between classes, collected by Robert C. Martin in the early 2000s. **Design patterns** are named solutions to design problems that keep recurring; the catalogue that made the term standard is *Design Patterns* (Gamma, Helm, Johnson and Vlissides, 1994), which describes 23 of them. Each rule and each pattern exists because the alternative caused a specific kind of trouble, and the trouble is the part worth learning.

## The problem: code that is hard to change

Picture a `Checkout` class that computes the price with `if customer_type == "sale"`, writes the order to a database, sends a receipt by email and appends a line to a log. It works. Then a new pricing rule arrives and you edit `Checkout`. The email provider changes and you edit `Checkout` again. You want to test the pricing arithmetic and find that the test needs a database and a mail server. One class has four reasons to change, and every edit puts the other three at risk.

All of the advice in this lesson aims at one measurable outcome: when a requirement changes, how many existing files do you have to edit, and how many unrelated tests can break? A good design makes the answer "one new file and no edits" for the kinds of change you expect. The qualifier matters. No design is flexible in every direction, and flexibility you do not use is cost without benefit.

## SOLID, one principle at a time

Three of the five you have already met. **Single responsibility** says a class should have one reason to change. Split `Checkout` along the lines of who asks for changes: pricing rules, storage, notification. **Open/closed** (lesson 7) says behaviour should be extended by adding code, not by editing code that works; a growing `if type == ...` chain is the sign it is being broken. **Dependency inversion** (lesson 8) says a class should depend on an interface and receive the implementation from outside, so `Checkout` is handed a pricing object and a notifier instead of creating them.

**Liskov substitution** (lesson 6) says an object of a subclass must work wherever the parent is expected. The standard failure is a `Square` that inherits from `Rectangle` and keeps its sides equal. A function that sets the width to 4 and the height to 5 expects an area of 20 and gets 25 from the square. A square is a rectangle in geometry; a changeable square is not a changeable rectangle in code. **Interface segregation** says no class should be forced to depend on methods it does not use. Its sign is an implementation full of methods that only raise "not supported".

| Letter | Principle | In one sentence | Sign that it is broken |
|---|---|---|---|
| **S** | Single responsibility | A class should have one reason to change | a `UserManager` doing database, email and validation |
| **O** | Open/closed | Extend behaviour by adding code, not editing working code | a growing `if type == ...` chain |
| **L** | Liskov substitution | Subclasses must be usable wherever the parent is | a `Square(Rectangle)` whose `set_width` surprises callers |
| **I** | Interface segregation | Many small interfaces beat one large one | classes implementing methods with `raise NotImplementedError` |
| **D** | Dependency inversion | Depend on abstractions; pass in the details | `new MySQLDatabase()` buried inside business logic |

## Three patterns you will use

**Strategy** (lesson 9) puts an interchangeable algorithm behind one interface. The user of the algorithm holds an object or a function and calls it without knowing which variant it has. In all three languages a function is enough when the strategy has one operation: any callable in Python, a `std::function` in C++, a function value in JavaScript.

**Observer** lets one object announce events to any number of listeners without knowing who they are. The mechanism is a list: `subscribe` appends a callback, and `publish` loops over the list and calls each one. Two consequences follow from that loop. Listeners run one after another, in the order they subscribed, inside the publisher's call, so a slow listener delays the publisher. And a listener that raises an exception stops the ones after it unless the publisher catches it. **Factory** puts the decision "which class do I create?" in one function. Callers pass a name or a setting and receive an object typed as the base class. A table from names to classes, called a registry, keeps the factory itself closed to modification. The diagram shows the three shapes.

```mermaid
flowchart LR
  subgraph Strategy
    C[Checkout] -->|uses| PS{{PricingStrategy}}
    PS --> R[Regular]
    PS --> S[Sale]
  end
  subgraph Observer
    ST[Store] -->|notify| O1[Logger]
    ST -->|notify| O2[EmailAlert]
  end
  subgraph Factory
    F["Shape.create('circle')"] --> CI[Circle]
    F --> SQ[Square]
  end
```

Two more are worth knowing by name. An **Adapter** wraps an object whose interface does not fit and exposes the interface your code expects. A **Decorator** wraps an object, keeps its interface, and adds behaviour such as logging, caching or retries around each call.

## What patterns cost and when not to use them

Every pattern adds indirection: an interface, extra classes, one more step when reading. A Strategy with one implementation, a Factory that builds one class and an Observer with one subscriber are cost with nothing bought. Observer has a specific price. The line `bus.publish("paid", data)` does not say what runs next, so the flow of the program can no longer be read from top to bottom, and bugs that depend on listener order are slow to find. Write the direct version first and introduce the pattern when the second variant exists.

**Singleton**, a class with exactly one instance reachable from anywhere, is the pattern to avoid. It is a global variable: every function that uses it has a dependency that its parameter list does not show, and tests that share it cannot run independently. Each language already gives you one shared instance where you need it. A Python module is executed once and cached, an ES module is evaluated once, and a C++ function-local `static` is initialised once in a thread-safe way since C++11. Prefer creating one object at program start and passing it to the classes that need it.

## Mistakes people make the first time

The most common mistake is designing from the pattern catalogue instead of from the problem, and ending up with five classes where a function with an `if` would do. The second is reading "single responsibility" as "one method per class". A responsibility is a reason to change, and a class with ten methods that all change together has one.

Observer has its own failure: subscribing and never unsubscribing. The publisher's list holds a reference to every callback, and each callback holds whatever it captured, so objects that should have been freed stay alive (lesson 5). Return an unsubscribe function from `subscribe`, as the JavaScript example does. With Liskov, the mistake is trusting the phrase "is a" from the real world. Test the behaviour: can every caller of the parent use the subclass without changes?

## In production

Node.js ships the Observer pattern as a core class, `EventEmitter` in the `node:events` module. HTTP servers and streams inherit from it, which is why server code reads `server.on("request", handler)`. The Node documentation states that `emit` calls the listeners synchronously in the order they were registered, so the two consequences above apply to every Node program. Node also guards against the leak: adding an 11th listener for one event prints `MaxListenersExceededWarning: Possible EventEmitter memory leak detected`, since the default limit is 10 per event. The limit is a diagnostic and can be raised with `setMaxListeners`. In your own publishers, pair every subscribe with an unsubscribe, call it when the listener's owner goes away, and keep listeners short because they run inside the publisher.
