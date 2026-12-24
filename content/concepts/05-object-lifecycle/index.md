---
title: Constructors, destructors and object lifecycle
order: 5
icon: ♻️
summary: How objects are initialised, copied and destroyed - reference counting in Python, deterministic destructors (RAII) and the rule of 0/3/5 in C++, and garbage collection in JavaScript.
why: Leaked files, double frees, dangling pointers and "why is my object still alive?" all come from misunderstanding lifecycle. C++ makes it explicit; Python and JS hide it until it bites.
widgets:
  - type: trace
    traces: {python: py-lifecycle, cpp: cpp-lifecycle, javascript: js-lifecycle}
compare:
  - ["Initialise", "`__init__` (after `__new__`)", "constructor + member initialiser list", "`constructor`"]
  - ["Clean up", "`__del__` (rarely) - prefer `with` + `__enter__/__exit__`", "destructor `~Class()` - runs at end of scope", "no destructors; explicit `close()`/`dispose()`, `try/finally`"]
  - ["When is memory freed?", "when the reference count hits 0 (+ cycle GC)", "end of scope (stack) or `delete` / smart pointer", "some time after unreachable (GC)"]
  - ["Copying", "`copy.copy` / `copy.deepcopy`; assignment only copies references", "copy constructor & copy assignment (rule of 3/5)", "`structuredClone`, `{...obj}` (shallow); assignment copies references"]
  - ["Default constructor", "`__init__` with defaults", "generated if you declare none", "an empty `constructor() {}` is implied"]
quiz:
  - q: "In C++, when is a local object's destructor called?"
    options: ["When the garbage collector runs", "At the closing brace of its scope", "Only when you call delete", "Never"]
    answer: 1
    explain: "Stack objects are destroyed deterministically at the end of their scope, in reverse order of construction. That's RAII."
  - q: "What does `del a` do in Python?"
    options: ["Destroys the object", "Removes the name `a`; the object dies only if nothing else refers to it", "Calls __init__ again", "Copies the object"]
    answer: 1
    explain: "`del` unbinds a name and decrements the reference count. The object is freed only when the count reaches zero."
  - q: "Which is the best way to make sure a file is closed in Python and JavaScript?"
    options: ["Rely on the garbage collector", "A destructor", "`with open(...)` in Python, `try { … } finally { file.close() }` in JS", "Restart the program"]
    answer: 2
    explain: "Garbage collection timing isn't guaranteed. Use explicit scope-based cleanup."
---

An object that holds something other than memory, such as an open file, a network connection or a lock, has to give it back, and the moment it does so depends on when the object dies. C++ destroys an object at a line you can point to. CPython usually does. JavaScript destroys it at no predictable time. This lesson covers how objects are initialised, copied and destroyed, and how to release what they hold reliably in each language.

## The problem: resources outlive the code that used them

A **resource** is anything a program must hand back when it is finished: memory, a file handle, a socket, a database connection, a lock. The operating system limits most of them; a common default on Linux is 1,024 open files per process. Without a lifecycle rule, release is a manual call: open the file, do the work, close the file. If the work raises an exception, the line that closes the file is skipped. That is a **leak**, and a server that leaks one handle per failed request stops accepting connections after about a thousand failures.

The opposite error is releasing too early. A **dangling pointer** or reference is one that still identifies an object after the object has been destroyed, and using it in C++ is undefined behaviour: the program may crash, or may read whatever now occupies that memory. Every lifecycle design answers two questions: who is responsible for the release, and at which point in the program it happens.

The diagram shows the five steps in the life of any object. The languages agree on the first three.

```mermaid
flowchart LR
  A["allocate<br/>memory"] --> I["initialise<br/>constructor"] --> U["use<br/>methods"] --> C["clean up<br/>destructor / close"] --> F["free<br/>memory"]
```

The disagreement is about the last two steps: when clean-up happens and what triggers it.

## When does an object die?

C++ is **deterministic**: the moment is fixed by the source code. An object on the stack is destroyed when execution leaves the block it was declared in, and its **destructor**, a method named `~Class()`, runs at that point. This also holds when the block is left because of an exception. Objects in the same block are destroyed in the reverse of the order they were built. A heap object dies when it is deleted, which in modern code means when the smart pointer that owns it is destroyed.

CPython, the standard Python interpreter, stores a **reference count** in every object: the number of references that currently lead to it. When the count reaches zero the object is freed at once, and its `__del__` method runs if it has one. Two objects that refer to each other never reach zero, so a separate cycle collector searches for such groups from time to time. Other Python implementations, such as PyPy, do not count references at all, so the language itself does not promise prompt destruction. JavaScript uses a **tracing garbage collector**: starting from the roots (global variables, the stack, closures) it marks every object it can reach and frees the rest, at times the engine chooses. JavaScript has no destructors.

| | Python | C++ | JavaScript |
|---|---|---|---|
| strategy | reference counting plus a cycle collector | you decide: scope, smart pointers, `delete` | tracing garbage collector |
| clean-up timing | at count zero in CPython; later for cycles | exactly at the end of the scope | unpredictable |
| tool for resources | `with` statement | RAII (destructors) | `try`/`finally`, `using` |

## Releasing resources at a known point

C++ builds resource handling on the destructor. The technique is called **RAII**, for "resource acquisition is initialisation": the constructor acquires the resource, the destructor releases it, and the object is placed on the stack. Since the destructor runs whenever the block is left, a function with several `return` statements and code that may throw has no path that skips the release. `std::unique_ptr`, `std::vector`, `std::fstream` and `std::lock_guard` all work this way.

Python and JavaScript cannot use the destructor for this, because it runs late or never. They tie release to leaving a block instead. Python's `with` statement accepts a **context manager**, an object with the methods `__enter__` and `__exit__`, and calls `__exit__` when the block ends, whether normally or through an exception. JavaScript uses `try`/`finally`, and recent runtimes, including Node 24, add the `using` declaration, which calls the object's `[Symbol.dispose]()` method at the end of the block. The principle is the same in all three: connect release to control flow, which you can see, and not to memory reclamation, which you cannot.

## Copying objects

Assignment in Python and JavaScript copies a reference, never an object. To get a second object you ask for a copy, and there are two depths. A **shallow copy** creates a new outer object whose fields refer to the same inner objects as the original. A **deep copy** duplicates everything reachable from the original. Python offers `copy.copy` and `copy.deepcopy`; JavaScript offers the spread syntax `{ ...obj }` for shallow copies and `structuredClone(obj)` for deep ones, which returns plain objects without the original class and refuses functions.

In C++, `Dog b = a;` runs the **copy constructor**. If you do not write one, the compiler generates a version that copies each member. That is correct when the members copy themselves properly, as `std::string` and `std::vector` do, and wrong for a raw pointer, where it copies the address so that two objects later free the same memory. The **rule of zero** says to hold only members that manage themselves and write none of the special functions. The **rule of three** says that if you must write a destructor, a copy constructor or a copy assignment, you need all three, and the **rule of five** adds the two move operations. A type that stands for one unique resource should forbid copying with `= delete` and allow **moving**, which transfers ownership and leaves the source empty.

## What it costs and the mistakes people make

Each strategy has a price. Reference counting adds an increment or decrement to every assignment of a reference and cannot free cycles without help. A tracing collector needs spare memory and pauses the program, usually for milliseconds, at moments you do not choose. C++ pays nothing at run time for scope-based destruction and moves the cost to the programmer, who must decide for every object who owns it. `std::shared_ptr` brings reference counting back, with an extra allocation for the count, so use `std::unique_ptr` unless ownership is truly shared.

The first mistake is trusting the collector to close things. A Python file left to `__del__` closes promptly in CPython until a cycle or a stored traceback keeps the object alive, and then it does not. The second is the unprotected release: a `close()` call that is not in a `finally` block or a `with` statement is skipped by the first exception. In C++ the classic errors are returning a reference to a local variable, copying a class that owns a raw pointer, and using an object after it has been moved from. In Python and JavaScript, a shallow copy that was expected to be independent produces changes that appear in both objects.

## In production

`std::lock_guard` in the C++ standard library is RAII in two lines: its constructor locks a mutex and its destructor unlocks it. The C++ Core Guidelines turn this into rules, R.1 "Manage resources automatically using resource handles and RAII" and CP.20 "Use RAII, never plain `lock()`/`unlock()`", because a manual `unlock()` is skipped by any early return or exception, and the next thread then waits forever. JavaScript shows the other side: the MDN documentation for `FinalizationRegistry` states that a conforming engine is not required to call clean-up callbacks at all. So in every language, release resources with the block-exit tool (`with`, RAII, `try`/`finally` or `using`), and treat `__del__` and finalizers as a last-resort safety net.
