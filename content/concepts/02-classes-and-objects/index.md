---
title: Classes and objects - how an object is born
order: 2
icon: 🧱
summary: What a class is, what an object is in memory, and exactly what happens - step by step - when Python, C++ and JavaScript create one.
why: Most OOP confusion (aliasing bugs, 'why didn't my copy change?', 'what is self?') disappears once you can picture where objects live and what variables actually hold.
widgets:
  - type: trace
    traces: {python: py-create, cpp: cpp-create, javascript: js-create}
compare:
  - ["Define a class", "`class Dog:`", "`class Dog { … };`", "`class Dog { … }`"]
  - ["Create an object", "`rex = Dog(\"Rex\", 3)`", "`Dog rex(\"Rex\", 3);` (stack) or `new Dog(…)` (heap)", "`const rex = new Dog(\"Rex\", 3);`"]
  - ["Constructor", "`__init__` (after `__new__` allocates)", "constructor with the class's name, member initialiser list", "`constructor(…)`"]
  - ["What a variable holds", "a reference to an object (always)", "the object itself, a reference (`&`) or a pointer (`*`)", "a reference to an object (primitives by value)"]
  - ["Where methods live", "in the class object", "in the program's code; the object holds only data", "on the prototype object (`Dog.prototype`)"]
  - ["Check the type", "`type(rex)`, `isinstance(rex, Dog)`", "known at compile time; `typeid`/`dynamic_cast` at run time", "`rex instanceof Dog`, `rex.constructor.name`"]
quiz:
  - q: "In Python, which method actually **allocates** a new object?"
    options: ["__init__", "__new__", "__call__", "__alloc__"]
    answer: 1
    explain: "`__new__` creates the object, and `__init__` then initialises it. You almost never write `__new__` yourself."
  - q: "In C++, `Dog rex(\"Rex\", 3);` inside a function creates the object…"
    options: ["on the heap", "on the stack, inside the function's frame", "in a garbage-collected area", "nowhere until you call new"]
    answer: 1
    explain: "Local objects live in the stack frame and are destroyed automatically at the end of the scope. `new` would put it on the heap."
  - q: "Where does `rex.bark` come from in JavaScript if `bark` isn't an own property of `rex`?"
    options: ["It's copied into every object", "From `Dog.prototype`, via the [[Prototype]] link", "From the global scope", "It throws"]
    answer: 1
    explain: "Methods defined in a class body are stored once on `Dog.prototype`; every instance finds them through its prototype link."
---

Most confusion about objects (two variables that change together, a copy that did not copy, what `self` is) comes from not knowing where an object is stored and what a variable holds. A class is a description; an object is a block of memory built from that description. This lesson follows one object from the moment it is requested to the moment your variable refers to it, in all three languages.

## Class and object

A **class** describes a kind of thing: which data each one holds and which methods it offers. An **object**, also called an **instance**, is one concrete thing built from that description, with its own values. Defining `class Dog` creates no dogs. Each call such as `Dog("Rex", 3)` creates one, and two calls create two objects whose data is independent: changing the age of `rex` does nothing to `pip`.

Every object has three properties, in every language. Its **identity** says which object it is; in practice this is its address in memory. Its **state** is the current value of its attributes. Its **behaviour** is the set of methods it gets from its class. Two objects can have equal state and different identity: two dogs both named Rex and aged 3 are still two dogs, and changing one leaves the other alone. Python's `is` compares identity and `==` compares state when the class defines how. JavaScript's `===` on two objects compares identity only.

The diagram shows one class and two objects made from it. Look at what is written once and what is written twice.

```mermaid
flowchart LR
  C["class Dog<br/>───────<br/>name, age<br/>───────<br/>bark()"] -->|"Dog('Rex', 3)"| R["rex<br/>name = 'Rex'<br/>age = 3"]
  C -->|"Dog('Pip', 1)"| P["pip<br/>name = 'Pip'<br/>age = 1"]
```

The method `bark` appears once, in the class. The values of `name` and `age` appear in each object.

## What happens when an object is created

Creating an object has the same three phases in every language. First the language **allocates**: it reserves enough memory to hold the object's data. Then it **initialises**: it runs the class's **constructor**, the special method whose job is to give the new object its starting values, with the new object passed in as `self` or `this`. Python's constructor is named `__init__`, C++ uses a function with the same name as the class, and JavaScript uses `constructor`. Last, the language hands back something your variable can hold.

The phases are separate because the memory is not yet a valid object after the first one. In C++ freshly allocated bytes contain whatever was there before; in Python and JavaScript the new object exists and has no attributes. The constructor is the one place that turns raw memory into an object that satisfies the rules of its class, so no caller ever sees a half-built `Dog`. If the constructor fails by raising an exception, the third phase does not happen and the variable is never assigned. The step-through below shows the three phases one at a time.

## Where the object lives and what the variable holds

Two regions of memory matter here. The **stack** gives each running function a block, called a frame, for its local variables, and releases the block when the function returns. The **heap** holds data whose lifetime is not tied to one function call; something must release it later, either your code or a **garbage collector**, a part of the language runtime that finds objects nothing refers to and frees them. A **reference** is a value that identifies an object without being the object.

Python and JavaScript put every object on the heap, and a variable holds a reference. `b = a` copies the reference, so there is still one object, now with two names, and a change made through `b` is visible through `a`. C++ gives you the choice, and the default is the opposite: a variable of class type is the object. `Dog rex("Rex", 3);` places the bytes of the object in the current stack frame, and `Dog b = a;` builds a second, independent object by copying every member. To get a second name for the same object you ask for it with a reference, `Dog& b = a;`. To put an object on the heap you ask for that too, with `std::make_unique<Dog>(...)`, and you receive a pointer.

| You write | Python / JavaScript | C++ |
|---|---|---|
| `b = a` | `b` refers to **the same object** (two names, one object) | `Dog b = a;` makes a **copy**; `Dog& b = a;` makes an alias |
| change via `b` | `a` sees the change | copy: `a` unchanged; reference: `a` changes |

Methods are stored apart from the object in all three languages: in the class object in Python, on the prototype object in JavaScript, and as ordinary compiled functions in C++. A Python or JavaScript object carries a hidden link to its class or prototype so that methods can be found while the program runs.

## What it costs and when not to write a class

The Python model pays for its flexibility in memory. Every object carries a header with a reference count and a pointer to its type: `sys.getsizeof(object())` reports 16 bytes on 64-bit CPython, and the integer `100` occupies 28 bytes where a C++ `int` occupies 4. Attributes are found by name at run time. For millions of small records it decides whether the data fits in memory, which is why numeric libraries store plain arrays of numbers instead of lists of objects. In C++ the example's `Dog` is 40 bytes with GCC on a 64-bit system (32 for the `std::string`, 4 for the `int`, 4 of padding), and a stack object costs nothing to allocate, while each heap object costs a call to the allocator.

Do not write a class for data that has no rules. A pair of coordinates passed from one function to another is a tuple or a `@dataclass` in Python, a `struct` in C++ and an object literal in JavaScript. Write the class when the constructor has something to check or the methods have something to protect.

## Mistakes people make the first time

The aliasing surprise comes first: `b = a` followed by a change through `b`, and then astonishment that `a` changed in Python or JavaScript, or that it did not change in C++. In Python, the next two are forgetting `self.` in the constructor (`name = name` assigns a local variable, and a later `rex.name` fails with `AttributeError: 'Dog' object has no attribute 'name'`) and putting a list at class level (`tricks = []`), which creates one list shared by every dog.

In C++, `Dog d();` does not create an object. It declares a function named `d` that returns a `Dog`, and g++ warns that `empty parentheses were disambiguated as a function declaration`; write `Dog d;` or `Dog d{};`. In JavaScript, calling the class without `new` fails with `TypeError: Class constructor Dog cannot be invoked without 'new'`. And `const rex` protects the variable, not the object: reassigning `rex` is a `TypeError`, while `rex.age = 4` succeeds.

## In production

JavaScript objects can gain properties at any time, yet engines run property access at close to the speed of a C++ member read. The V8 team's article "Fast properties in V8" describes how: each object points to a **hidden class** that records which properties it has and where they are stored. Objects that receive the same properties in the same order share one hidden class, and the code at each property access remembers the last hidden class it saw and the position it found. Objects built in different orders get different hidden classes and take the slower path. The decision for your code: assign every property in the constructor, always in the same order, and do not add properties to an object later.
