---
title: Composition over inheritance
order: 9
icon: 🔗
summary: Build objects out of other objects. Has-a relationships, delegation, dependency injection, and why "favour composition" is the most quoted OOP advice.
why: Deep inheritance trees break when requirements change ("a flying, swimming robot duck?"). Composition lets you mix and swap behaviours at run time, and it's how most real-world code is structured.
compare:
  - ["Hold a part", "`self.engine = Engine()`", "`Engine engine_;` (value member, lives inside the object)", "`this.engine = new Engine()`"]
  - ["Shared / optional part", "a reference (all Python names are references)", "`std::shared_ptr<Engine>` / `Engine*` / `std::optional<Engine>`", "a reference"]
  - ["Exclusive ownership", "convention", "`std::unique_ptr<Engine>` or a value member", "convention"]
  - ["Delegation", "a method that forwards: `return self.engine.start()`", "same, or `using` for some cases", "same"]
  - ["Swap behaviour at run time", "assign a new strategy object", "`std::unique_ptr<Strategy>` / `std::function`", "assign a new object or function"]
  - ["Inject dependencies", "pass them to `__init__`", "pass references/smart pointers to the constructor", "pass them to the constructor"]
quiz:
  - q: "A `Car` has an `Engine`. Which relationship is that?"
    options: ["Inheritance (is-a)", "Composition (has-a)", "Polymorphism", "Encapsulation"]
    answer: 1
    explain: "A car is not an engine; it *contains* one, so Car holds an Engine member."
  - q: "Why does composition make code easier to test?"
    options: ["It runs faster", "You can pass in fake parts (e.g. a fake payment gateway) through the constructor", "It removes the need for tests", "It hides all methods"]
    answer: 1
    explain: "Injected dependencies can be replaced by fakes or stubs, so the class is tested in isolation."
  - q: "In C++, what's the difference between a member `Engine engine_;` and `std::unique_ptr<Engine> engine_;`?"
    options: ["None", "The first lives inside the Car object; the second is a separately allocated object the Car owns (and can be swapped or null)", "The first is shared", "The second can't be destroyed"]
    answer: 1
    explain: "A value member is part of the object's memory. A unique_ptr owns a separate heap object, which allows polymorphic parts and replacement."
---

Inheritance fixes what a class is at the moment you write it, but most variation in real programs is in what an object has or uses, and that varies independently and sometimes while the program runs. **Composition** means building an object out of other objects that it holds as attributes and forwarding work to them. The advice in the title comes from the book *Design Patterns* (Gamma, Helm, Johnson and Vlissides, 1994), which states it as "favor object composition over class inheritance".

## The problem: one hierarchy, several independent choices

Model ducks that differ in two ways: how they fly (with wings, not at all, by rocket) and how they sound (quack, squeak, silent). With inheritance alone, every combination is a class: `FlyingQuackingDuck`, `FlyingSqueakingDuck`, and so on. Three ways to fly and three sounds give nine subclasses, and a fourth way to fly adds three more. Two independent choices multiply.

The hierarchy fails in two further ways. Subclasses inherit what they must not have: a `RubberDuck` that extends `Duck` receives `fly()` and has to override it to do nothing, which breaks the substitution rule from lesson 6. And the choice is frozen. An object cannot change its class while the program runs, so a duck that acquires a rocket would have to be replaced by a different object. The diagram shows where the first two subclasses already lead.

```mermaid
flowchart TB
  subgraph Inheritance explosion
    D[Duck] --> FD[FlyingDuck]
    D --> SD[SwimmingDuck]
    FD --> FSD[FlyingSwimmingDuck]
    SD --> FSD2[FlyingSwimmingDuck again?]
    D --> RD[RubberDuck - can't fly but inherits fly]
  end
```

`FlyingSwimmingDuck` needs two parents or duplicated code, and `RubberDuck` has a method it should not have.

## The composition answer: hold a part and delegate to it

Each varying behaviour moves into its own small class with one method: `FlyWithWings`, `CannotFly` and `RocketPowered` each define `fly()`. A `Duck` has an attribute that refers to one of them, and its `perform_fly` method calls `self.fly_behaviour.fly()`. Forwarding a call to an object you hold is called **delegation**. Three flying classes and three sound classes, six in all, now cover the nine combinations, and a fourth way to fly adds one class. The count is a sum instead of a product.

Because the part is an attribute, assignment replaces it: `rubber.fly_behaviour = RocketPowered()`. The duck remains the same object, with its identity and its other attributes untouched, and behaves differently from the next call on. Hiding interchangeable behaviours behind one interface and holding one of them is the **Strategy pattern** (lesson 11). When the interface has a single method, a plain function does the job, as the `quack` argument in the examples shows. In the diagram, the hollow diamonds mean "holds".

```mermaid
classDiagram
  class Duck {
    -fly_behaviour FlyBehaviour
    -quack_behaviour QuackBehaviour
    +perform_fly()
    +perform_quack()
    +set_fly(FlyBehaviour)
  }
  class FlyBehaviour {
    <<interface>>
    +fly()
  }
  FlyBehaviour <|.. FlyWithWings
  FlyBehaviour <|.. CannotFly
  FlyBehaviour <|.. RocketPowered
  Duck o-- FlyBehaviour
  Duck o-- QuackBehaviour
```

`Duck` has no subclasses in this design. All the variation sits below the two interfaces.

## What the object holds, in three languages

In Python and JavaScript an attribute holds a reference, so a part is always a separate object on the heap. Whether the whole owns the part is a convention: several objects may share one part, and the garbage collector frees it when the last reference is gone. C++ makes you state the relationship in the type of the member. A **value member** such as `Engine engine_;` places the engine's bytes inside the car's bytes. It is constructed before the body of the car's constructor runs and destroyed straight after the car's destructor body, with no allocation and no pointer to follow. Its type is fixed at compile time, so it cannot be exchanged for a subclass.

For a part that is polymorphic or replaceable, a C++ class holds a `std::unique_ptr<FlyBehaviour>`: it owns a heap object of any subclass, can be reassigned, and deletes the old object when it is. A reference or raw pointer member means "uses, does not own", and the part must outlive the object that points at it. Design notation has names for these degrees of ownership.

| Relationship | Meaning | Example |
|---|---|---|
| **Composition** | the part's life is tied to the whole | a `House` and its `Room`s |
| **Aggregation** | the part exists independently | a `Team` and its `Player`s |
| **Association** | objects know about each other | a `Student` and a `Course` |

## What it costs and when inheritance is still right

Composition costs forwarding code. With inheritance, every method of the parent is available on the subclass for free. With composition, each operation the whole wants to offer is a one-line method that calls the part, and wrapping a class with 20 methods takes 20 such lines. It also costs objects and wiring: a duck is now three objects, each call follows one more reference, and some code has to create the parts and pass them in. Keep that construction code in one place near the start of the program.

Inheritance remains right when the subclass must be usable wherever the parent is used and wants all of the parent's interface. Exception hierarchies are the model case, and so are base classes a framework requires you to extend, such as Python's `unittest.TestCase`. The working rule: inherit to be substitutable, compose to reuse code. If you only want some of another class's behaviour, hold an instance.

## Mistakes people make the first time

The first mistake is creating the part inside the constructor, as in `self.engine = Engine(300)`. The class is then tied to that one engine and cannot be tested with a fake. Pass the part in as an argument. The second is exposing the part and letting callers write `car.engine.start()`. Every caller now depends on the engine's interface, and the car can no longer change how it starts. Give the car a `start()` method that delegates.

The third is the reverse of this lesson: making every behaviour a strategy object when it never varies. A duck whose way of flying will not change needs a method, not an interface with one implementation. In C++, watch the constructor order: a value member without a default constructor must be initialised in the member initialiser list, or the build fails with `no matching function for call to 'Engine::Engine()'`.

## In production

`std::stack` in the C++ standard library is a container adapter. It does not inherit from a container. It holds one, a `std::deque<T>` by default, as a member, and offers only `push`, `pop`, `top`, `empty` and `size`. Calling `s.insert(...)` fails to compile with `'class std::stack<int>' has no member named 'insert'`, so the last-in, first-out rule cannot be broken from outside. Python teaches the same lesson from the other side. A subclass of `dict` that overrides `__setitem__` is bypassed by the constructor and by `update()`, which do not call the override. The standard library's answer is `collections.UserDict`, which holds a real dictionary in its `data` attribute and routes those operations through methods you can override. To restrict or customise a container, wrap it.
