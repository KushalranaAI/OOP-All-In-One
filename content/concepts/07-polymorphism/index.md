---
title: Polymorphism and dynamic dispatch
order: 7
icon: 🎭
summary: One call, many behaviours. How each language finds the right method at run time - MRO lookup, prototype chains, vtables - plus duck typing, overloading and templates.
why: Polymorphism is what lets you add a new shape, payment method or file format without touching the code that uses them. It's the payoff of the whole OOP toolbox.
widgets:
  - type: dispatch
    mode: lookup
compare:
  - ["Run-time polymorphism", "always - every method call is looked up", "only for `virtual` functions (through a pointer/reference)", "always - prototype-chain lookup"]
  - ["Mechanism", "attribute lookup along the MRO", "vtable + vptr", "[[Prototype]] chain"]
  - ["Duck typing", "yes - 'if it has .area(), it's a shape'", "only at compile time, via templates/concepts", "yes"]
  - ["Overloading (same name, different params)", "no - use default args / `functools.singledispatch`", "yes - chosen at compile time", "no - check arguments inside one function"]
  - ["Compile-time polymorphism", "-", "templates, `if constexpr`, concepts", "-"]
  - ["Object slicing", "impossible (references only)", "possible! `Animal a = dog;` copies only the Animal part", "impossible (references only)"]
quiz:
  - q: "In C++, `Animal& pet = dog; pet.speak();` calls Dog::speak only if…"
    options: ["speak is public", "speak is declared virtual in Animal", "Dog is final", "pet is a pointer"]
    answer: 1
    explain: "Without `virtual`, the compiler binds the call to Animal::speak using the variable's static type."
  - q: "What is 'duck typing'?"
    options: ["Inheriting from a Duck class", "Using an object based on the methods it has, not its declared type", "Type casting", "A Python-only syntax"]
    answer: 1
    explain: "'If it walks like a duck and quacks like a duck…'. Python and JavaScript call `.quack()` on anything that has it."
  - q: "What is object slicing in C++?"
    options: ["Splitting an array", "Copying a derived object into a base-class value, losing the derived part", "A sorting algorithm", "Deleting half an object"]
    answer: 1
    explain: "`Animal a = dog;` copies only the Animal sub-object. Use references or pointers to keep polymorphic behaviour."
---

Code that handles several kinds of object usually starts as an `if`/`elif` chain on a type tag, and every new kind means editing every chain. **Polymorphism**, from the Greek for "many forms", replaces the chain with one call whose target is chosen by the object itself. **Dynamic dispatch** is the mechanism that makes that choice while the program runs, and each of the three languages implements it differently.

## The problem: a type test in every function

Suppose a drawing program must total the area of circles, rectangles and triangles. Without polymorphism each shape is a record with a `kind` field, and the function that computes an area tests it:

```py
def area(shape):
    if shape["kind"] == "circle":
        return 3.14159 * shape["r"] ** 2
    elif shape["kind"] == "rectangle":
        return shape["w"] * shape["h"]
    raise ValueError(f"unknown kind: {shape['kind']}")
```

The same chain then appears in `perimeter`, `draw` and `describe`. Adding a hexagon means finding and editing all four functions, some of them in files you do not own, and the one you miss fails only when a hexagon reaches it while the program is running.

With polymorphism each class defines its own `area` method, and the code that uses shapes makes one call, `shape.area()`. Adding a `Hexagon` is one new class; the loop that totals the areas is not touched. Being able to extend a program by adding code instead of editing existing code is called the **open/closed principle**: open for extension, closed for modification. The diagram shows one call site and three possible targets.

```mermaid
flowchart LR
  L["for shape in shapes:<br/>total += shape.area()"] --> C[Circle.area<br/>πr²]
  L --> R[Rectangle.area<br/>w·h]
  L --> T[Triangle.area<br/>½·b·h]
```

The loop contains no class names. Which arrow is followed depends on the object that `shape` refers to in that pass.

## How the call finds its code

Python and JavaScript look up every method by name at the moment of the call. Python searches the classes in the object's method resolution order; JavaScript follows the prototype chain; the first match runs. Neither language asks whether the classes are related. The only requirement is that the object has a method with that name when the call executes. This is **duck typing**: an object is acceptable because of the methods it has, not because of the class it was built from. A `Hexagon` that does not inherit from `Shape` works in the loop, and in JavaScript so does a plain object with an `area` function.

C++ has two kinds of call, and the default is the fast, inflexible one. For an ordinary member function the compiler picks the function from the declared type of the variable. This is **static binding**: through a `Shape&` that refers to a `Circle`, a non-virtual `kind()` runs the `Shape` version. For a function declared `virtual`, the compiler builds one table per class, the **vtable**, holding the address of that class's version of each virtual function. Every object of such a class begins with a hidden pointer, the **vptr**, to the table of its class. The call `s->area()` compiles to three steps: read the vptr from the object, read the address in the slot for `area`, call that address. A `Circle`'s table has `Circle::area` in that slot and a `Rectangle`'s has `Rectangle::area`, so the same compiled call reaches different code. Use the explorer below to pick an object and a method and watch each language search.

## Other kinds of polymorphism

**Overloading** means several functions share one name and differ in their parameter types. C++ supports it and chooses among them at compile time from the types of the arguments: `print(42)` calls `print(int)` and `print(std::string("hi"))` calls the other. Python and JavaScript do not have overloading. A second definition with the same name replaces the first, so calling the two-parameter version with one argument fails. Python's `functools.singledispatch` offers a substitute that chooses an implementation from the run-time type of the first argument; in JavaScript you inspect the arguments inside one function.

**Generic** code, written with templates in C++, is polymorphism resolved entirely by the compiler. `template <typename T> double area_of(const T& thing)` accepts any type that has an `area()` member. The compiler generates a separate copy of the function for each type it is used with, so there is no vtable and the call can be inlined. The price is that the type must be known at compile time: a `Circle` and a `Hexagon` cannot sit in the same `std::vector` this way, because a vector has one element type.

## What it costs and when not to use it

A virtual call in C++ costs two memory reads and an indirect call, and it usually prevents the compiler from inlining the function. Each object with virtual functions grows by one pointer, 8 bytes on a 64-bit system, which turns a 4-byte object into a 16-byte one after alignment. In a loop over millions of small objects that is measurable; in code that handles a mouse click it is not. In Python and JavaScript every call is already a run-time lookup, so polymorphism adds no further cost.

The cost that applies everywhere is to the reader. Looking at `shape.area()` you cannot tell which code runs without knowing the class of the object, and a search for the definition returns one candidate per class. Polymorphism also favours one direction of change. Adding a new kind is one new class, while adding a new operation means editing every class. When the set of kinds is small and fixed and the operations keep growing, a single function with an `if` chain or a `match` statement keeps each operation in one place and is the better design.

## Mistakes people make the first time

In C++, the first mistake is storing polymorphic objects by value. A `std::vector<Shape>` cannot hold a `Circle`; when the base class is concrete, the assignment copies only the base part, and when it is abstract the code does not compile. Store pointers, as in `std::vector<std::unique_ptr<Shape>>`. The second is leaving out `virtual`. A function with the same name in the subclass then hides the parent's version instead of overriding it, and which one runs depends on the type of the variable, as the example's `kind()` shows.

In Python and JavaScript the mistake is assuming an object has the method. Nothing checks until the call runs, and the error (`AttributeError: 'Square' object has no attribute 'area'` or `TypeError: s.area is not a function`) appears at the call, which may be far from the line that put the wrong object in the list. Tests that exercise every class are the defence, and lesson 8 adds declared interfaces. The last mistake is bringing the chain back: a loop full of `isinstance(s, Circle)` tests has the syntax of polymorphism and the maintenance cost of the original.

## In production

Python's `json.dump(obj, fp)` writes JSON text to `fp`, and the documentation describes `fp` as a file-like object that supports `.write()`. That one method is the whole requirement. The same function writes to a file opened with `open()`, to an in-memory `io.StringIO`, to `sys.stdout`, or to an object of your own class that defines `write`; passing an object without it fails with `AttributeError: 'object' object has no attribute 'write'`. The authors of `json` never needed a list of supported destinations. Write your own functions the same way: call the smallest set of methods you need, do not test the type of the argument, and say in the documentation which methods are required.
