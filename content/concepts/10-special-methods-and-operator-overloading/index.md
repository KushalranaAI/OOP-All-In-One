---
title: Special methods and operator overloading
order: 10
icon: ✨
summary: Make your objects feel built in. Printing, comparing, adding, iterating, using them as dictionary keys - via Python dunder methods, C++ operators and JavaScript's well-known symbols.
why: A `Money` or `Vector` class that supports `a + b`, `==` and printing is far nicer to use (and harder to misuse) than one with `add_to()` and `is_equal()` methods.
compare:
  - ["Printable text", "`__str__` (users) / `__repr__` (developers)", "`friend std::ostream& operator<<(std::ostream&, const T&)`", "`toString()` / `[Symbol.toPrimitive]`"]
  - ["Equality", "`__eq__` (and `__hash__` to use in sets/dicts)", "`bool operator==(const T&) const` (C++20: `= default`)", "no overloading - write `equals(other)`"]
  - ["Ordering", "`__lt__` + `functools.total_ordering`", "`auto operator<=>(const T&) const = default;` (C++20)", "a `compareTo` method / sort comparator"]
  - ["Arithmetic", "`__add__`, `__mul__`, `__radd__`…", "`T operator+(const T&) const`", "not possible - use methods (`a.add(b)`)"]
  - ["Iteration", "`__iter__` / `__next__`", "`begin()` / `end()` → range-for", "`[Symbol.iterator]()` → for…of"]
  - ["Indexing / calling", "`__getitem__`, `__len__`, `__call__`", "`operator[]`, `operator()`", "Proxy objects; plain functions"]
quiz:
  - q: "You define `__eq__` on a Python class. What happens to `__hash__`?"
    options: ["Nothing", "It's set to None, so instances can't be used in sets/dicts until you define __hash__", "It's generated automatically", "It raises an error at class creation"]
    answer: 1
    explain: "Equal objects must have equal hashes, so Python disables the default identity hash when you define __eq__."
  - q: "Can you overload `+` for your own classes in JavaScript?"
    options: ["Yes, with operator+", "No - but Symbol.toPrimitive controls how the object converts to a number/string", "Yes, with __add__", "Only for strings"]
    answer: 1
    explain: "JS has no operator overloading. `+` converts objects to primitives first, which you can customise."
  - q: "Why is `operator<<` for printing usually a non-member (friend) function in C++?"
    options: ["It's faster", "Its left operand is the stream (std::cout), not your object", "Members can't be const", "Friends are required for templates"]
    answer: 1
    explain: "`std::cout << money` calls `operator<<(std::cout, money)`. A member function would need `money << std::cout`."
---

A `Money` class that makes callers write `a.add_to(b).is_equal(c)`, and that cannot be printed, sorted or stored in a set, is harder to use correctly than a built-in number. Each language defines a fixed list of specially named methods that its own syntax calls: operators, printing, length, loops. Supplying the ones for operators is called **operator overloading**. Python and C++ allow it. JavaScript does not, and offers hooks for conversion and iteration instead.

## The problem: objects the language cannot work with

Write a Python class with a constructor and nothing else, and try to use it like a value. `print(coffee)` shows `<__main__.Money object at 0x...>`, the class name and a memory address. `Money(350) == Money(350)` is `False`, because the default comparison asks whether the two are the same object. `sorted(wallet)` fails with `TypeError: '<' not supported between instances of 'Money' and 'Money'`. None of these features knows what your type means until you tell it.

You tell it by defining methods with reserved names. The language rewrites each piece of syntax as a call to one of them on your object: `a + b` becomes a call to the addition method, a `for` loop asks for an iterator, printing asks for a text form. The diagram shows three pieces of syntax and the method each language calls.

```mermaid
flowchart LR
  A["a + b"] --> P1["Python: a.__add__(b)"]
  A --> C1["C++: a.operator+(b)"]
  A --> J1["JS: no hook - converts both to primitives"]
  S["print(a) / cout << a / `${a}`"] --> P2["__str__"]
  S --> C2["operator<<"]
  S --> J2["toString / Symbol.toPrimitive"]
  F["for x in a"] --> P3["__iter__"]
  F --> C3["begin() / end()"]
  F --> J3["[Symbol.iterator]"]
```

Implement the methods on the right and your class works with the syntax on the left.

## How the call is resolved

Python's special methods have two leading and two trailing underscores and are known as **dunder** methods. `a + b` calls `__add__` as defined on the class of `a`; Python looks on the class and ignores an attribute of that name set on one instance. If the method returns the special value `NotImplemented`, meaning "I do not handle this operand", Python tries the reflected method on the right-hand operand, `__radd__`. If that fails too, it raises `TypeError: unsupported operand type(s) for +: 'Money' and 'int'`. The reflected step is what lets `sum(wallet)` work: `sum` starts from `0`, the integer declines to add a `Money`, and `Money.__radd__(0)` answers.

In C++ an operator is a function whose name is the keyword `operator` followed by the symbol. `a + b` is a call to `a.operator+(b)` or to a free function `operator+(a, b)`. The compiler chooses the function at compile time from the types of the operands, the same way it chooses among overloaded functions, so there is no lookup while the program runs. A combination nobody defined is a build error: `no match for 'operator+' (operand types are 'Money' and 'int')`.

JavaScript operators cannot be redefined. Applied to objects, `+`, `-` and `<` first convert each operand to a **primitive**, a plain number or string, by calling the object's `[Symbol.toPrimitive]` method, or `valueOf` and `toString` if that is absent, and then operate on the primitives. In the example, `coffee < cake` compares 350 with 425, while `coffee + cake` produces the string `"3.50 USD4.25 USD"`. `==` between two objects compares identity and calls no hook. Arithmetic and equality on JavaScript objects are therefore named methods, `add` and `equals`.

## Equality, hashing and ordering

Defining value equality brings an obligation. Sets and dictionaries are hash tables: they compute a **hash**, an integer derived from the object's value, to decide where to store and find it. Two objects that compare equal must produce the same hash, or a set will hold both and fail to find either by value. Python enforces half of this for you: a class that defines `__eq__` without `__hash__` becomes unhashable, and putting an instance in a set raises a `TypeError` that says `unhashable type: 'Money'`. Compute the hash from the same fields that equality compares, and only from fields that never change, because an object whose hash changes while it sits in a set is lost. C++ asks for a specialisation of `std::hash` before a type can go in a `std::unordered_set`.

Ordering needs less. In Python, define `__lt__` and let the `functools.total_ordering` decorator derive `<=`, `>` and `>=` from it and `__eq__`. In C++20, one line, `auto operator<=>(const Money&) const = default;`, compares the members in declaration order and provides all four comparisons. JavaScript has no ordering hook; you pass a comparison function to `sort`.

## What it costs and when not to overload

An operator hides a function call. A reader who sees `a + b` assumes it is cheap, has no side effects and leaves `a` unchanged, so an overload must keep those promises. Arithmetic operators return a new object and do not modify their operands; the in-place forms such as `+=` are separate methods (`__iadd__`, `operator+=`) that may. Equality must be symmetric: `a == b` and `b == a` give the same answer. Each `+` on objects also allocates a result, which matters in a Python loop over millions of values and rarely elsewhere.

Overload an operator only when the type already has an accepted meaning for it: money, vectors, matrices, durations, file paths. `user + group` forces the reader to open your class to learn what it does, and a method named `add_to_group` would have said it. When two operands should not be combined, refuse. The examples raise an error on adding dollars to euros instead of returning a number that means nothing.

## Mistakes people make the first time

In Python, the first is defining `__str__` and not `__repr__`. `print(coffee)` then looks right, and `print([coffee])` shows `<__main__.Money object at 0x...>`, because containers display their elements with `__repr__`. Define `__repr__` first; `__str__` falls back to it. The second is raising an exception inside `__eq__` or `__add__` for a foreign type. Return `NotImplemented` so that Python can ask the other operand.

In C++, a conversion operator that is not marked `explicit` is the classic trap. With a plain `operator bool`, the expression `money + 1` compiles: the object converts to `true`, then to `1`, and the result is `2`. Write `explicit operator bool`. In JavaScript, the trap is expecting `==` to use your `equals` method; `new Money(350) == coffee` is `false` whatever the class defines.

## In production

Python's `datetime` module shows overloading with discipline. Subtracting two `datetime` objects returns a `timedelta`: 25 December 09:30 minus 21 December 09:00 is `timedelta(days=4, seconds=1800)`. Adding a `timedelta` to a `datetime` returns a `datetime`. Adding two `datetime` objects has no meaning, and the library refuses it with `TypeError: unsupported operand type(s) for +: 'datetime.datetime' and 'datetime.datetime'`. JavaScript's `Date` shows what conversion alone gives you: `d2 - d1` is the difference in milliseconds, `347400000` for the same two moments, and `d1 + d2` is two date strings joined together. When you overload, define the combinations that have a meaning, return a type that fits the result, and make every other combination an error.
