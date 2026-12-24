---
title: Attributes, methods, self and this
order: 3
icon: 🎯
summary: Instance vs class (static) members, what self and this really are, and why a method always knows which object it's working on.
why: Mixing up instance and class-level data, or losing `this` in JavaScript callbacks, are among the most common real-world bugs.
widgets:
  - type: trace
    traces: {python: py-self, cpp: cpp-this, javascript: js-this}
compare:
  - ["The current object", "`self` - an explicit first parameter", "`this` - a hidden pointer (`this->x`, usually just `x`)", "`this` - decided at call time"]
  - ["Instance data", "`self.x = …` in `__init__`", "member variables declared in the class", "`this.x = …` or class fields `x = 0;`"]
  - ["Class-level data", "class attribute `total = 0`", "`static int total;`", "`static total = 0;`"]
  - ["Class-level method", "`@classmethod` (gets `cls`) or `@staticmethod`", "`static` member function (no `this`)", "`static method() {}`"]
  - ["Read-only method", "convention only", "`const` member function: `int area() const`", "convention only (or `Object.freeze`)"]
  - ["Calling a method", "`obj.m()` = `Class.m(obj)`", "`obj.m()` → `Class::m(&obj)`", "`obj.m()` sets `this = obj`"]
quiz:
  - q: "In Python, `a.increment()` is equivalent to…"
    options: ["increment(a)", "Counter.increment(a)", "a.__dict__['increment']()", "Counter.increment()"]
    answer: 1
    explain: "Methods are functions stored on the class. Accessing them through an instance binds that instance as the first argument (self)."
  - q: "What does a C++ `static` member function NOT have?"
    options: ["a return type", "a `this` pointer", "parameters", "access to static data"]
    answer: 1
    explain: "Static member functions belong to the class, not to an object, so there is no `this`."
  - q: "Why does `const inc = a.increment; inc();` fail in a JavaScript class?"
    options: ["Methods can't be stored in variables", "`this` is undefined because nothing is before the dot", "inc is not a function", "Classes forbid copying"]
    answer: 1
    explain: "`this` depends on how a function is called. Use `a.increment.bind(a)` or an arrow function to keep it."
---

A method is written once in the class, yet each call must act on one particular object, and some data belongs to no particular object at all. This lesson explains how `self` and `this` identify the object, where instance data and class-level data are stored, and the two bugs that come from confusing them: the shadowed class attribute in Python and the lost `this` in JavaScript.

## The problem: one function, many objects

Suppose a program has two counters. Without objects you would keep each count in its own variable and write `increment(counter_a)`, passing the data in by hand on every call. The weakness is that nothing connects the function to the data: a caller can pass a value of the wrong kind, and the function has to be found by a global name that says nothing about which data it belongs with. A method closes that gap. You write `a.increment()`, the language finds the function through the object, and it passes the object in for you.

The second problem is data that describes the whole class: how many counters exist, a conversion factor, a default setting. Stored inside every object, it becomes N copies that can disagree. Stored in a global variable, it is detached from the class it describes. So classes have two kinds of members. An **instance member** exists once per object: every counter has its own `count`. A **class member**, called a **static member** in C++ and JavaScript, exists once for the class, however many objects there are, including zero.

In the diagram, `total` and `reset_total` carry a `$` mark, which is how this notation labels class-level members.

```mermaid
classDiagram
  class Counter {
    +count int           (one per object)
    +total$ int          (one for the class)
    +increment()
    +reset_total()$
  }
```

With three `Counter` objects in memory there are three `count` values and still one `total`.

## How a method finds its object

Writing `a.increment()` asks the language for two separate things: find the function named `increment` for this object, then call it with `a` as a hidden first argument. All three languages do both steps, at different moments, and that timing explains most of the surprises.

Python does the binding at lookup. `a.increment` first checks the object's own attributes, then the class. It finds a plain function on the class, and because the lookup went through an instance, Python wraps the function and the instance together in a **bound method** object. Calling it inserts the instance as the first argument, which the function receives under the name `self`. The pair travels together, so `m = a.increment; m()` still works. C++ does the binding at compile time. The compiler picks the function from the declared type of `a` and emits a direct call that passes the address of `a` as a hidden parameter named `this`. JavaScript does the binding at the call. `a.increment` returns the bare function, with no memory of `a`. The value of `this` is decided by the shape of the call expression: `a.increment()` sets `this` to whatever is left of the dot, while a bare `f()` sets it to `undefined` inside a class.

| Language | You write | What really happens |
|---|---|---|
| Python | `a.increment()` | `Counter.increment(a)`, where `a` arrives as **self** |
| C++ | `a.increment()` | `Counter::increment(&a)`, where `&a` arrives as **this** |
| JavaScript | `a.increment()` | `increment` runs with **this = a**, because `a` is before the dot |

Step through the trace below in each language to watch `self` or `this` change between calls.

## Where instance and class data live

Instance data is stored in the object. In Python that is the object's own attribute table, in C++ it is the bytes of the object itself, and in JavaScript it is the object's own properties. Class data is stored somewhere else: on the class object in Python, in a fixed memory location that exists for the whole run of the program in C++, and as a property of the class function in JavaScript (`Counter.total`). That is why `sizeof` in C++ does not count static members, and why a class-level value can be read before any object has been created.

Reading and writing follow different rules in Python, and this is the trap. Reading `self.total` falls back to the class when the instance has no attribute of that name. Assigning to `self.total` always writes to the instance. So `self.total += 1` reads the class value, adds one, and stores the result as a new instance attribute that hides the class value from then on. After two increments on `a` and one on `b`, `Counter.total` is still `0` while `a.total` is `2` and `b.total` is `1`. Write class data through the class: `Counter.total += 1`. JavaScript fails differently: instances do not see static members at all, so `this.total++` in an instance method reads `undefined` and stores `NaN`. In C++ the mistake cannot be made, because the compiler resolves the name `total` to the one static variable.

## Methods that read and methods that change

Methods divide into queries, which return information and leave the object as it was (`area()`, `is_empty()`), and commands, which change it (`deposit()`, `reset()`). C++ lets you state the difference and have it checked. A member function declared `const` receives `this` as a pointer to a constant object, so any assignment to a member inside it is a compile error, and an object reached through a `const` reference accepts only `const` methods. Python and JavaScript have no equivalent check; the method name is the only signal.

A method that needs the class but no particular object is a **class method** in Python (it receives the class as `cls`) and a static method in C++ and JavaScript. Its main use is an alternative constructor, such as `Temperature.from_fahrenheit(212)`. A function that needs neither the object nor the class does not need to be in the class at all.

## What it costs and the mistakes people make

Class-level data that changes is global state under another name. Every instance and every test in the program sees the same `readings_taken`, so two tests that create temperatures affect each other's counts. In JavaScript the common fix for the lost `this`, an arrow function stored in a field, has a memory cost: the function is created again for every instance instead of being shared, so 10,000 objects hold 10,000 copies of it.

The error messages for these mistakes are worth learning to read. Forgetting `self` in a Python method definition gives `TypeError: D.m() takes 0 positional arguments but 1 was given`; the one argument is the instance that Python passed for you. Passing a JavaScript method as a callback and calling it later gives `TypeError: Cannot read properties of undefined (reading 'celsius')`; the `undefined` is `this`. Using an instance member inside a C++ static function gives `invalid use of member 'Temperature::celsius_' in static member function`; there is no `this` to read it from.

## In production

React's class components made the lost `this` a daily bug for JavaScript developers. The React documentation for handling events states that class methods are not bound by default, and that if you pass `this.handleClick` to `onClick` without binding it, `this` is `undefined` when the function is called. The documented fixes were `this.handleClick = this.handleClick.bind(this)` in the constructor, or defining the handler as an arrow-function class field. Apply the same rule everywhere a JavaScript method is handed to other code to call later (`setTimeout`, `addEventListener`, `array.map`): pass `() => obj.method()` or `obj.method.bind(obj)`, never the bare `obj.method`. In Python the bound method already carries its object, so `callback = obj.method` is safe.
