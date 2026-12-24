---
title: Abstraction, abstract classes and interfaces
order: 8
icon: 🧩
summary: Describe what something can do without saying how. Abstract base classes and Protocols in Python, pure virtual functions in C++, and abstract patterns and duck-typed interfaces in JavaScript.
why: Programming against abstractions ("anything with send(message)") is what lets you swap an email sender for an SMS sender, or a real database for a fake one in tests.
widgets:
  - type: builder
compare:
  - ["Abstract class", "`class Shape(ABC):` + `@abstractmethod`", "a class with at least one pure virtual `= 0` function", "convention: throw in the base method / check `new.target`"]
  - ["Can you instantiate it?", "no - TypeError", "no - compile error", "only prevented by your own check"]
  - ["Interface (no implementation)", "`typing.Protocol` (structural) or an all-abstract ABC", "a class with only pure virtual functions + virtual destructor", "duck typing (TypeScript adds `interface`)"]
  - ["Structural typing", "`Protocol` - fits if it has the methods", "templates / C++20 `concept`", "always (duck typing)"]
  - ["Implement several", "inherit from several ABCs", "inherit from several interface classes", "implement the methods; no declaration needed"]
quiz:
  - q: "What makes a C++ class abstract?"
    options: ["The keyword abstract", "At least one pure virtual function (`= 0`)", "A private constructor", "Having no data members"]
    answer: 1
    explain: "`virtual double area() const = 0;` makes the class abstract; subclasses must override it to be instantiable."
  - q: "How is a `typing.Protocol` different from an ABC?"
    options: ["It's faster", "Classes satisfy it just by having the right methods - no inheritance needed", "It can't have methods", "It only works at run time"]
    answer: 1
    explain: "Protocols are structural: type checkers accept any object with matching methods. ABCs are nominal: you must inherit or register."
---

A class that creates the exact object it depends on, such as `EmailNotifier()`, cannot be used with any other, and cannot be tested without sending a real email. **Abstraction** means writing code against a description of what an object can do instead of against one class that does it. That description is called an **interface**. This lesson shows how each language declares one, and who checks it and when.

## The problem: code welded to one implementation

Picture an `OrderService` whose `place_order` method creates an `EmailNotifier` and calls `send` on it. To send a text message instead, you edit `OrderService`. To test `place_order`, you either let the test send real email or you cannot run it without a network. The class knows two things: what it needs (something that can send a message) and who provides it (`EmailNotifier`). Only the first is necessary.

The fix has two parts. `OrderService` stops creating the notifier and receives one from outside, usually through its constructor; handing an object the things it depends on is called **dependency injection**. And it restricts itself to one method, `send(message)`. Any class with that method is an **implementation** of the interface, including a **fake** written for tests that stores messages in a list instead of sending them. The diagram shows the result: the service points at the interface, and the three implementations point at it too.

```mermaid
classDiagram
  class Notifier {
    <<interface>>
    +send(message)*
  }
  Notifier <|.. EmailNotifier
  Notifier <|.. SmsNotifier
  Notifier <|.. FakeNotifier
  class OrderService {
    -notifier Notifier
    +place_order()
  }
  OrderService --> Notifier : depends on the abstraction
```

No arrow connects `OrderService` to a concrete notifier. Both sides depend on the abstraction, which is the **dependency inversion principle**.

## Abstract classes and interfaces

An **abstract class** is a class that cannot be instantiated because at least one of its methods is declared without a body. Such a method is an **abstract method**, and a subclass must implement every one of them before objects of the subclass can be created. An abstract class may also contain ordinary methods, which its subclasses share. `Shape` is the standard example: `describe()` is written once in `Shape` and calls `area()`, which each subclass supplies.

An interface is the limiting case: no implemented methods and no data, only the list of methods a caller may rely on. Choose an abstract class when the implementations share code or data, and an interface when they share nothing but the method signatures. A class can implement several interfaces without the problems of multiple inheritance, because interfaces carry no state to conflict. Try the "Shape (abstract)" preset in the class builder below to see the three languages side by side.

## Who checks the contract, and when

Languages differ on what it takes to satisfy an interface. Under **nominal typing** a class satisfies it only by declaring so, normally by inheriting from it. Under **structural typing** a class satisfies it by having the right methods, with no declaration. C++ interfaces are nominal and checked by the compiler. A function declared `virtual ... = 0` is **pure virtual**, a class with one is abstract, and `Shape s;` fails with `cannot declare variable 's' to be of abstract type 'Shape'`. A subclass that forgets one method is abstract as well, and the same error appears where you try to create it. C++20 **concepts** add a structural check, also at compile time, for templates.

Python offers both styles and checks them at different moments. A class that inherits from `ABC` and marks methods with `@abstractmethod` is nominal. When such a class is created, Python records the names of the abstract methods that are still missing, and it refuses to build an instance while that set is not empty: `TypeError: Can't instantiate abstract class HalfDone without an implementation for abstract method 'area'`. The error arrives when the object is created, which is earlier and clearer than an `AttributeError` at the first call. `typing.Protocol` is structural: a class matches if it has the methods, and the check is done by a separate type-checking tool such as mypy before the program runs. At run time a `Protocol` enforces nothing.

JavaScript has no language support for either. An interface is an agreement in the documentation, backed by conventions: a base method that throws, a constructor that tests `new.target`, or a check such as `typeof notifier.send === "function"` where the object enters your code. TypeScript adds `interface` and `abstract class` declarations that are checked at compile time and removed from the JavaScript it produces.

## What it costs and when not to use it

Every interface is one more name and one more step for the reader. To learn what `notifier.send` does, you have to find which implementation was passed in, and that decision is made somewhere else in the program. An interface with a single implementation and no test fake buys nothing for that price. Introduce the interface when the second implementation appears, which is often the fake. In Python and JavaScript this costs nothing later, because callers that only call `send` do not change. In C++ it means changing signatures, and each call becomes a virtual call, so decide somewhat earlier there, and still not on speculation.

Interfaces are also expensive to change. Adding one method to an interface breaks every implementation at once. Keep them small, one to three methods, and split a large one by caller: the code that sends notifications and the code that configures them need different interfaces.

## Mistakes people make the first time

The first mistake is deriving the interface from one class by copying all of its public methods. If `Notifier` includes `set_smtp_host`, a text-message sender cannot implement it. Write the interface from the caller's side: list what `OrderService` calls and nothing else. The second is a return value that leaks the implementation. A `send` that returns an SMTP status code ties every caller to email again.

Each language has its own trap. In Python, `@abstractmethod` in a class that does not inherit from `ABC` has no effect, and the class instantiates without complaint. In JavaScript, a base method that throws reports the problem only when the missing method is called: in the example, `new HalfDone()` succeeds and the failure comes from `describe()`. In C++, an interface class without a `virtual` destructor makes deleting an implementation through an interface pointer undefined behaviour.

## In production

Python's `collections.abc` module is a library of abstract base classes for containers. Inherit from `collections.abc.Sequence`, implement two abstract methods, `__getitem__` and `__len__`, and the base class supplies `__contains__`, `__iter__`, `__reversed__`, `index` and `count`, all written in terms of those two. Leave one out and creating an object fails with `TypeError: Can't instantiate abstract class Bad without an implementation for abstract method '__getitem__'`. The standard library uses the same classes as the vocabulary for its own types: `isinstance(x, collections.abc.Iterable)` is true for any object whose class defines `__iter__`. When you write a container, inherit from the matching class there instead of from `list` or `dict`. You implement the minimum, and the rest is guaranteed to be consistent with it.
