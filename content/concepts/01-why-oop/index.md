---
title: Why object-oriented programming?
order: 1
icon: 💡
summary: From loose variables and functions to objects that keep data and behaviour together. What problem OOP solves, and the four ideas it's built on.
why: Every large codebase you'll meet - Django, Qt, React's ecosystem, game engines, the browser itself - is organised around objects. Knowing why helps you use the tools well instead of copying syntax.
compare:
  - ["Paradigm", "multi-paradigm; everything is an object (even ints and functions)", "multi-paradigm; OOP is optional, zero-cost by design", "multi-paradigm; objects + prototypes, functions are objects"]
  - ["Typing", "dynamic (with optional type hints)", "static, checked at compile time", "dynamic (TypeScript adds static types)"]
  - ["Typical use of OOP", "modelling domains, frameworks (Django models)", "performance-critical systems, games, GUIs (Qt)", "UI components, Node services, browser APIs (DOM objects)"]
quiz:
  - q: "Which idea means *one interface, many implementations*?"
    options: ["Encapsulation", "Inheritance", "Polymorphism", "Abstraction"]
    answer: 2
    explain: "Polymorphism lets code call `shape.area()` without knowing which shape it has. Each class supplies its own implementation."
  - q: "What is the main thing a class bundles together?"
    options: ["Files and folders", "Data and the functions that work on that data", "Only functions", "Only variables"]
    answer: 1
    explain: "A class groups *state* (attributes/fields) with *behaviour* (methods), so the rules for the data live next to the data."
---

A program that keeps its data in loose variables and its rules in separate functions has no single place where a rule is guaranteed to hold. **Object-oriented programming** (OOP) is a way of organising code that packs each piece of data together with the only functions allowed to change it, into one unit called an object.

## The problem: data and rules drift apart

Take a bank account with one rule: the balance never goes below zero. In **procedural** code, meaning code written as a set of functions that operate on separate data, the balance is a variable and `withdraw` is a function that receives it.

```py
balance = 100
def withdraw(balance, amount):
    return balance - amount        # nothing stops a negative balance

balance = withdraw(balance, 500)   # balance is now -400
balance = -9999                    # and any line can skip the function entirely
```

Two things are wrong, and only one of them can be repaired by editing `withdraw`. The function does not check the amount, which one `if` would fix. The last line is the real problem: any statement anywhere in the program can assign to `balance` without calling `withdraw` at all. A condition that must be true every time anyone looks at the data is called an **invariant**. Procedural code can state an invariant in a comment, but it cannot enforce one. With 300 functions in 40 files, a negative balance in a report could have come from any assignment in any of them, so the search area for the bug is the whole program.

## The OOP answer: put the rules next to the data

An **object** is a region of memory that holds some data plus a link to the functions that operate on that data. The pieces of data are its **attributes** (C++ calls them data members, JavaScript calls them properties). The functions are its **methods**. A **class** is the definition, written once, that says which attributes every object of that kind has and which methods it offers. Each object built from a class is an **instance** of it: `alice_account` and `bob_account` are two instances of `Account`, each with its own balance, sharing the same methods.

A method call such as `acct.withdraw(30)` is an ordinary function call with one extra argument, the object itself. Python names that argument `self`; C++ and JavaScript name it `this`. Inside `withdraw`, the code compares the amount with the balance of that one object and, if the rule would break, refuses by raising an **exception**: a signal that stops the normal flow of the program until some caller handles it. Because outside code reaches the balance only through methods, the invariant is checked in one place, and the search area for a negative balance shrinks from the whole program to the methods of one class.

The diagram shows who can touch the data. Count the lines into `balance` on each side.

```mermaid
flowchart LR
  subgraph Procedural
    D1[(balance)] --- F1[deposit] & F2[withdraw] & F3[report] & F4["any other code"]
  end
  subgraph Object-oriented
    direction TB
    O["Account object<br/>───────<br/>- balance<br/>───────<br/>+ deposit()<br/>+ withdraw()"]
    X[other code] -->|"only via methods"| O
  end
```

On the left the count grows with every new function. On the right it stays at the number of methods the class defines.

## The four ideas the rest of the course builds on

OOP is usually summarised as four ideas. **Encapsulation** is what the previous section showed: the data is hidden and the methods are the only way in. **Abstraction** follows from it. A caller depends on what a method promises ("withdraw takes money out or raises an error"), not on how the class stores the balance, so the class can change its storage from a number to a list of transactions without any caller changing.

**Inheritance** lets you define a new class by naming an existing one and writing only the differences: a `SavingsAccount` is an `Account` plus an interest rate. **Polymorphism** means the same call, `shape.area()`, runs different code depending on the class of the object, and the choice is made while the program runs. It replaces chains of `if kind == "circle"` scattered through the callers.

| Idea | One sentence | Lesson |
|---|---|---|
| **Encapsulation** | hide the data, expose safe operations | 04 |
| **Abstraction** | describe what something does, not how | 08 |
| **Inheritance** | build a specialised class from a general one | 06 |
| **Polymorphism** | one call, different behaviour depending on the object | 07 |

## Three languages, three object models

In Python every value is an object, and an object's attributes are found by name while the program runs. A misspelt attribute is therefore discovered only when that line executes, as `AttributeError: 'Account' object has no attribute 'nope'`. In C++ a class is a layout fixed by the **compiler**, the program that translates source code into machine code before anything runs. The compiler knows the byte position of every member, so a misspelt member stops the build with `'class Account' has no member named 'nope'`.

JavaScript sits between them. An object is a collection of named properties plus a hidden link to another object, its **prototype**. When a property is not found on the object, the engine follows that link and looks there. Reading a property that does not exist gives `undefined` without any error, and only calling it fails, with `TypeError: a.nope is not a function`. The practical consequence: C++ finds a whole class of mistakes before the program starts, while Python and JavaScript find the same mistakes only on the lines your tests execute.

## What it costs and when not to use it

A class adds names, indirection and a second place to look when reading code. A 30-line script that reads a file, transforms each line and prints the result is clearer as three functions, because there is no state that outlives a call and no invariant to protect. The signal for a class is the pair: data that lives across many calls, and a rule about that data.

Speed is not the reason to avoid classes. In C++ a class without `virtual` functions costs the same memory and time as a C struct with the same fields. In CPython 3.14, 2 million method calls and 2 million plain function calls each took about 0.12 s on the machine used to check this lesson. The real cost is in design: state hidden inside objects that change over time is harder to test than a function that only maps inputs to outputs.

## Mistakes people make the first time

The first mistake is using a class as a folder for unrelated functions. If the methods never read or write the object's attributes, there is no object, only a namespace, and modules already provide that. The second is adding a "getter" and a "setter" method for every attribute. Code that calls `set_balance(get_balance() - 30)` has rebuilt the public variable from the first section, with more typing and the same unprotected invariant.

The third mistake is starting from nouns. Beginners list the things in the real world (`Bank`, `Branch`, `Customer`, `Card`) and write a class for each before knowing which rules the program must keep. Start from the rule instead: find an invariant, find the data it constrains, and those two together are a class.

## In production

Python 3.4 added the `pathlib` module (PEP 428) to the standard library. Before it, a file path was a plain string passed to functions in `os.path`: `os.path.join(base, "data", "a.txt")`, `os.path.splitext(p)[1]`, `os.path.exists(p)`. Every one of those functions takes the path as its first argument, and nothing stops a caller from passing a string that is not a path. `pathlib.Path` bundles the path with its operations: `Path(base) / "data" / "a.txt"`, `p.suffix`, `p.exists()`, `p.read_text()`. The older functions were kept and still work for one-off calls. When you find several functions that all take the same first argument and share rules about it, write the class. When you do not, keep the functions.
