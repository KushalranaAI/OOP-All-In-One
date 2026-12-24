---
title: Encapsulation and access control
order: 4
icon: 🔐
summary: Hide an object's data behind methods that enforce its rules. Public, protected and private in C++; conventions and name mangling in Python; true #private fields and closures in JavaScript.
why: Encapsulation is what lets you change how a class works inside without breaking everyone who uses it, and it's how classes protect their invariants ("a balance is never negative").
widgets:
  - type: access
compare:
  - ["Public", "everything by default", "`public:`", "everything by default"]
  - ["Protected", "`_name` (convention only)", "`protected:` - class and subclasses", "`_name` (convention only)"]
  - ["Private", "`__name` → name-mangled to `_Class__name`", "`private:` - only the class (and friends)", "`#name` - enforced by the language"]
  - ["Enforced by", "nobody - 'we're all consenting adults'", "the compiler", "the language (SyntaxError) for `#`"]
  - ["Getter / setter", "`@property` / `@x.setter`", "methods `x()` / `set_x()`", "`get x()` / `set x(v)`"]
  - ["Make immutable", "`@dataclass(frozen=True)`, properties without setters", "`const` members / const objects", "`Object.freeze(obj)`, no setters"]
quiz:
  - q: "What is the *main* purpose of making a field private?"
    options: ["Speed", "Saving memory", "Protecting the object's rules (invariants) and freedom to change the implementation", "Hiding secrets from attackers"]
    answer: 2
    explain: "Access control is about design, not security: outside code can only use the methods, which keep the data valid."
  - q: "In Python, inside `class Derived(Base)`, what does `self.__z` refer to?"
    options: ["Base's __z", "self._Derived__z", "self.__z literally", "an error at class creation"]
    answer: 1
    explain: "Name mangling uses the class where the code is written, so Derived's `self.__z` is `self._Derived__z`, not `_Base__z`."
  - q: "Which JavaScript syntax creates a truly private field?"
    options: ["_count", "private count", "#count", "Symbol('count')"]
    answer: 2
    explain: "`#count` is checked by the language: accessing it outside the class body is a SyntaxError. `_count` is just a naming convention."
---

A class can keep its rules only if outside code cannot write to its data directly. **Encapsulation** means keeping an object's data private and offering public methods as the only way to read or change it. The three languages enforce this in three different ways: the C++ compiler refuses to build code that breaks it, JavaScript refuses to parse such code, and Python does not enforce it at all and relies on a naming convention.

## The problem: invariants any code can break

A bank account promises that its balance is never negative. A temperature in kelvin is never below zero. A date never holds 31 February. If any code can assign to the fields, those promises hold only as long as every one of those assignments repeats the check. With 50 places that write `account.balance = ...`, the one that forgets creates a bug that shows up later, somewhere else, when a report prints a negative number.

The second problem is change. If 50 call sites read `account.balance` as a stored number, you cannot later compute the balance from a list of transactions, or switch from a floating-point number to an integer count of cents, without editing all 50. Public data is a promise about how the class is built inside. Encapsulation splits a class into an **interface**, the public methods that callers may rely on, and an **implementation**, everything else, which the class is free to change.

The diagram shows the two routes to the data. One passes through code that checks the rules; the other is blocked.

```mermaid
flowchart LR
  OUT[outside code] -->|"deposit(50): allowed"| M{{public methods<br/>check the rules}}
  OUT -. "balance = -500: blocked" .-x D[(private data)]
  M --> D
```

Every change to the data now runs through a method, so the invariant has to be checked in one place only.

## Levels of access

Languages with access control offer up to three levels. A **public** member can be used by any code. A **private** member can be used only by code written inside the class itself. A **protected** member can be used by the class and by its **subclasses**, which are classes that inherit from it (lesson 6).

Protected is weaker than it looks. Anyone can write a subclass, so a protected field is reachable by any programmer willing to type `class Mine : public Account`. Treat protected members as part of a second interface, the one offered to subclass authors, and change them as carefully as public ones. The default that works: private data, public methods, and protected only for the few operations a subclass is meant to call.

| | inside the class | subclasses | everyone else |
|---|---|---|---|
| **public** | yes | yes | yes |
| **protected** | yes | yes | no |
| **private** | yes | no | no |

Click through the matrix below for the exact behaviour and error message in each language.

## Three languages, three kinds of enforcement

C++ checks access when it compiles. Every use of a member name is compared with the access level declared for it, and a violation stops the build. There is no cost while the program runs, because the check no longer exists by then: a private `int` occupies the same 4 bytes as a public one. Access is granted per class, not per object, so a method of `Account` may read the private members of any other `Account` passed to it, which is what makes comparison and copying possible.

Python enforces nothing. A single leading underscore, `_history`, is a convention that means "internal, may change without notice". Two leading underscores trigger **name mangling**: inside the class body the compiler rewrites `__balance` to `_Account__balance`. The purpose is to stop a class and its subclasses from colliding on a name by accident, not to hide the value, and `acct._Account__balance` reads it from anywhere. The rewrite uses the class whose body contains the code, so the same text `self.__balance` written inside a subclass `Savings` means `_Savings__balance`, a different attribute that does not exist.

JavaScript added real privacy in the 2022 edition of the language. A field named `#balance` can be mentioned only between the braces of the class that declares it; anywhere else the text `obj.#balance` is a `SyntaxError`, reported when the file is parsed and before any line runs. JavaScript does not know the type of `obj` in advance, so it makes the name itself private to a region of source code. A private field is not a property: `Object.keys`, `JSON.stringify` and `obj["#balance"]` do not see it. There is no protected level, and subclasses cannot reach a parent's `#` fields.

## Getters, setters and "tell, don't ask"

A **getter** is a method that returns the value of one field, and a **setter** is a method that assigns one. Adding both for every field restores public data with more typing. Prefer methods that perform a meaningful operation: `account.withdraw(30)` instead of `account.set_balance(account.get_balance() - 30)`. In the second form the caller does the arithmetic and makes the decision, so the rule lives in every caller again. Tell the object what you want done and let it decide whether that is allowed.

Python and JavaScript soften the choice with **properties**: `@property` in Python and `get`/`set` in JavaScript make attribute syntax run a method. You can start with a plain public attribute and later replace it with a property that validates, and no caller changes. That is why Python code does not write `get_x()` methods in advance. C++ has no properties. Turning a public member `a.x` into a function means rewriting every use as `a.x()`, which is why C++ style makes data private from the first day.

## What it costs and the mistakes people make

Encapsulation costs code, and it removes shortcuts. A test cannot reach in to set up a private field; it has to drive the object through its public methods, which is slower to write and is also the only test that proves the interface works. JavaScript `#` fields have a specific cost: a method that touches one fails when the object is wrapped in a `Proxy`, with `TypeError: Cannot read private member #x from an object whose class did not declare it`, and `structuredClone` and `JSON.stringify` leave private data out. In Python, name mangling surprises subclass authors, so the community default is one underscore, with two reserved for names that would otherwise clash.

Three mistakes are common. The first is treating privacy as security. Access control protects programmers from their own errors; a debugger, a pointer cast or `_Account__balance` reads private data, so never store a secret on the assumption that `private` guards it. The second is returning the internal object itself: a `history()` method that returns the real list lets the caller append a fake entry, and the invariant is bypassed without touching a private name. Return a copy, an immutable view such as a tuple, or in C++ a `const` reference. The third is the getter and setter pair for every field, described above.

## In production

Python's `fractions.Fraction` stores a fraction in two internal attributes, `_numerator` and `_denominator`, and exposes them as read-only properties. Its invariant is that the pair is always in lowest terms with a positive denominator: `Fraction(6, -8)` is stored as `-3` and `4`. Assigning `f.numerator = 5` fails with `AttributeError: property 'numerator' of 'Fraction' object has no setter`. Because no caller can change one part alone, equality and hashing can compare the two stored integers directly, with no normalising at each comparison. Do the same whenever two fields must agree with each other: expose neither for writing, offer read-only properties, and make every operation return or leave behind a valid object.
