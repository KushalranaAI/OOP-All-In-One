---
title: Inheritance
order: 6
icon: 🧬
summary: Build specialised classes from general ones - calling the parent constructor, overriding methods, extending with super(), and what multiple inheritance (the diamond) means in each language.
why: Inheritance is everywhere in frameworks (you subclass Django's View, Qt's QWidget, JS's HTMLElement). Used well it removes duplication; used badly it creates the most rigid code there is.
widgets:
  - type: dispatch
    mode: diamond
compare:
  - ["Syntax", "`class Dog(Animal):`", "`class Dog : public Animal {`", "`class Dog extends Animal {`"]
  - ["Call the parent constructor", "`super().__init__(name)`", "`Dog(std::string n) : Animal(std::move(n)) {}`", "`super(name)` - required before using `this`"]
  - ["Call the parent's method", "`super().speak()`", "`Animal::speak()`", "`super.speak()`"]
  - ["Multiple inheritance", "yes - order decided by the C3 MRO", "yes - ambiguity errors; `virtual` inheritance for diamonds", "no - one parent; use mixins/composition"]
  - ["Is-a check", "`isinstance(d, Animal)`, `issubclass(Dog, Animal)`", "`dynamic_cast<Dog*>(p)` (needs a virtual function)", "`d instanceof Animal`"]
  - ["Prevent subclassing", "`@typing.final` (checked by type checkers)", "`class Dog final`", "not built in"]
quiz:
  - q: "In JavaScript, what happens if a subclass constructor uses `this` before calling `super(...)`?"
    options: ["Nothing special", "ReferenceError - this isn't initialised until super() returns", "this refers to the parent", "It calls super automatically"]
    answer: 1
    explain: "In derived classes the parent constructor creates the object, so `this` only exists after `super()`."
  - q: "For `class D(B, C)` with `B(A)` and `C(A)`, what is Python's MRO?"
    options: ["D, B, A, C, A", "D, B, C, A, object", "D, C, B, A, object", "D, A, B, C"]
    answer: 1
    explain: "C3 linearisation keeps the local order (B before C) and puts A after both of its subclasses."
  - q: "Which relationship is a good fit for inheritance?"
    options: ["Car → Engine", "Square → Shape", "Order → Customer", "Player → Inventory"]
    answer: 1
    explain: "A square *is a* shape. The others are *has-a* relationships, so model them with composition (chapter 9)."
---

Two classes that share most of their data and methods should not be written twice. **Inheritance** lets one class, the **subclass** (also called the derived or child class), take over everything another class, the **parent** (also called the base class or superclass), defines, and state only what differs. It is the tightest link two classes can have.

## The problem: the same code in several classes

A `Dog` and a `Cat` both have a name and a `describe()` method that prints the name and the sound; only the sound differs. Without inheritance you have two bad options. You can copy `describe()` into both classes, and then every bug fix has to be made twice, or three times once `Puppy` arrives. Or you can write one class with a `kind` field and an `if kind == "dog"` test inside every method, and then every new kind of animal means editing every method.

Inheritance gives a third option. The shared parts go into a class `Animal`. `Dog` names `Animal` as its parent and receives all of its attributes and methods. It can add members (`fetch`), and it can **override** a method, meaning define a method with the same name that replaces the parent's version for objects of the subclass. The test for whether this fits is the phrase "is a": a puppy is a dog, and a dog is an animal. In the diagram, each arrow points from a subclass to its parent.

```mermaid
classDiagram
  Animal <|-- Dog
  Animal <|-- Cat
  Dog <|-- Puppy
  class Animal {
    +name
    +speak()
    +describe()
  }
  class Dog {
    +speak()
    +fetch()
  }
  class Cat {
    +speak()
  }
  class Puppy {
    +speak()
  }
```

`describe()` is written once, in `Animal`, and all four classes have it.

## How the language finds an inherited method

An object of a subclass holds all the data of its parent plus its own. When a method is called, the search for its name starts at the object's own class and moves towards the parent until the name is found. Python searches a list computed when the class is created, the **method resolution order** or MRO: for a `Puppy` it is `Puppy, Dog, Animal, object`. JavaScript follows prototype links: `Puppy.prototype`, then `Dog.prototype`, then `Animal.prototype`, then `Object.prototype`. In C++ the compiler performs the search while compiling, and the object's memory starts with the `Animal` part followed by the members `Dog` adds; in the example, `sizeof(Animal)` is 40 bytes and `sizeof(Dog)` is 72.

The search starts at the object's real class even when the calling code is inside the parent. `describe()` in `Animal` calls `self.speak()`. For a `Dog` object that call finds `Dog.speak`, not `Animal.speak`. This is what makes overriding useful: the parent fixes the overall procedure and the subclass supplies one step. It is also the risk. The parent's method now depends on code in a subclass that its author never saw. In C++ this happens only for functions marked `virtual`, which lesson 7 explains.

## Three things every subclass does

A subclass initialises the parent's part first, because the parent's constructor is what makes the inherited attributes valid. C++ enforces the order: the base class is constructed, then the members, then the constructor body runs. JavaScript enforces it too: inside a subclass constructor, `this` does not exist until `super(...)` has returned, and touching it earlier is a `ReferenceError`. Python does not enforce it. Leave out `super().__init__(name)` and the object is created without `name`, and the failure comes later, as `AttributeError: 'Dog' object has no attribute 'name'`.

A subclass overrides where behaviour differs, keeping the same parameters so that callers need not know which class they have. And it extends instead of replacing when the parent's work is still needed: the override calls the parent's version (`super().describe()`, `Animal::describe()`, `super.describe()`) and adds to the result. The rule that governs overriding is the **Liskov substitution principle**: code written for an `Animal` must keep working, unchanged, when handed any subclass. An override may do more than the parent did. It must not refuse inputs the parent accepted or return something callers cannot use. If a subclass has to disable an inherited method, the "is a" claim was false and inheritance is the wrong tool.

## Multiple inheritance and the diamond

When a class has two parents that share a grandparent, the search order is no longer obvious. Take `D(B, C)` where `B` and `C` both inherit from `A`, and `A` and `C` each define `hello`. Python settles it with an algorithm called **C3 linearisation**, which produces one list in which every class comes before its parents and the parents keep the order of the `class` line: `D, B, C, A, object`. `D().hello()` therefore runs the version in `C`, even though `B` is listed first, because `C` comes before `A` in the list. This is also why `super()` means "the next class in the MRO" and not "my parent".

C++ allows multiple inheritance and refuses to guess. By default a `D` object contains two separate `A` parts, one through each parent, and a call that could mean either one is a compile error: `request for member 'hello' is ambiguous`. You resolve it by naming the path, `d.B::hello()`, or by declaring the shared base `virtual` so that only one `A` part exists. JavaScript allows one parent only. Shared behaviour is added with **mixins**: functions that take a class and return a subclass of it. Use multiple inheritance for mixins only, small classes with no data of their own that add one capability. Try the cases in the diamond explorer below.

## What it costs and the mistakes people make

Inheritance exposes the inside of the parent to the subclass. A subclass that overrides one method depends on which other parent methods call it, and a later change inside the parent can break subclasses without any change to their code. This is known as the **fragile base class** problem. The hierarchy is also fixed when the class is written: an object cannot change its class while the program runs, and features that vary independently (walks, swims, flies) need a class for every combination. Reach for composition (lesson 9) when the relationship is "has a" or "uses a".

The most common mistake is inheriting to reuse code where "is a" is false. A `Stack` that inherits from Python's `list` also inherits `insert`, so any caller can place an item at the bottom. In C++, three errors recur. A base class without a `virtual` destructor makes `delete` through a base pointer undefined behaviour; g++ warns `deleting object of polymorphic class type 'Animal' which has non-virtual destructor`. Assigning a `Dog` to an `Animal` variable copies only the `Animal` part, which is called **slicing**. And a misspelt override silently creates a new function, unless you write `override`, in which case the compiler reports `marked 'override', but does not override`.

## In production

The exceptions built into Python are a class hierarchy. `FileNotFoundError` and `PermissionError` are subclasses of `OSError`, an arrangement introduced by PEP 3151 in Python 3.3, and `OSError` is a subclass of `Exception`. An `except` clause matches an exception of the named class or any subclass, so `except OSError:` handles every operating-system failure and `except FileNotFoundError:` handles one. JavaScript's errors work the same way: `class ValidationError extends Error`, tested with `err instanceof ValidationError`. This is inheritance doing what it is good at: classification, two or three levels deep, with subclasses that add almost no behaviour. In your own programs, define one base exception class and derive the specific errors from it, so each caller can choose how precisely to catch.
