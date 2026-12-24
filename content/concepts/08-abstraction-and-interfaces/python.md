### Abstract base classes

```py
from abc import ABC, abstractmethod

class Shape(ABC):
    @abstractmethod
    def area(self) -> float: ...

    def describe(self) -> str:                    # concrete method shared by all shapes
        return f"{type(self).__name__} with area {self.area():.2f}"

Shape()     # TypeError: Can't instantiate abstract class Shape without an implementation for abstract method 'area'
```

`ABC` stands for abstract base class. The body `...` is a placeholder that does nothing. Python stores the names of the unimplemented abstract methods in `Shape.__abstractmethods__`, and a subclass becomes instantiable only when its own set is empty, meaning it has overridden every one.

### Protocols: interfaces by structure

```py
from typing import Protocol

class Notifier(Protocol):
    def send(self, message: str) -> None: ...

class EmailNotifier:                              # no inheritance
    def send(self, message: str) -> None:
        print("email:", message)

def alert(n: Notifier) -> None:                   # a type checker accepts anything with send(str)
    n.send("server down")
```

`EmailNotifier` never mentions `Notifier`. A type checker compares the methods and accepts it; the running program compares nothing. Use an ABC when implementations share code and you want the error at object creation. Use a `Protocol` when you want a contract that existing classes and test fakes satisfy without being edited. Adding `@runtime_checkable` allows `isinstance(x, Notifier)`, which tests only that the method names exist, not their parameters.

### Trace the example

The loop tries to instantiate `Shape` and `HalfDone`. Both have `area` in their set of missing abstract methods, so both calls raise `TypeError`, and the two messages differ only in the class name. `HalfDone` shows that inheriting from an abstract class without filling the gap leaves the subclass abstract.

`Square(3)` can be created because `Square` defines `area`. `describe()` is inherited from `Shape`; it calls `self.area()`, gets `9`, and prints `Square with area 9.00`.

`OrderService(EmailNotifier())` stores the notifier, and `place_order("book")` calls `send` on it, printing `  email: order placed: book`. The second service receives a `FakeNotifier`. The same `place_order` code runs, and this time `send` appends to a list. The test can then read `fake.sent` and prints `['order placed: pen']`. `OrderService` was not changed between the two runs, and no email was needed to check its behaviour.
