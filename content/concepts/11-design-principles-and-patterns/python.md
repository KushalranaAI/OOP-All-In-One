### Strategy, Observer and Factory in Python

```py
from dataclasses import dataclass, field
from typing import Callable

# Strategy: pass a function
def checkout(total: float, pricing: Callable[[float], float]) -> float:
    return pricing(total)

# Observer: a list of callbacks
@dataclass
class Store:
    _listeners: list[Callable[[str], None]] = field(default_factory=list)
    def subscribe(self, fn): self._listeners.append(fn)
    def sell(self, item): [fn(f"sold {item}") for fn in self._listeners]

# Factory: alternative constructors + a registry
class Shape:
    registry: dict[str, type["Shape"]] = {}
    def __init_subclass__(cls, **kw):          # runs for every subclass and registers it
        super().__init_subclass__(**kw)
        Shape.registry[cls.__name__.lower()] = cls
    @classmethod
    def create(cls, kind: str, *args): return cls.registry[kind](*args)
```

Python's functions and classes are objects, which shortens all three patterns. A strategy is any callable: the built-in `sorted(words, key=len)` takes its ordering rule that way. An observer list is a list of functions. `field(default_factory=list)` gives each `Store` its own list; a plain `= []` default would be shared. The factory uses `__init_subclass__`, a hook Python calls on the parent each time a subclass is defined, so a new shape registers itself and `create` never needs editing.

### Singletons

A Python module is executed once, on first import, and then cached in `sys.modules`. A module-level object is therefore already shared by every importer. Prefer passing objects in explicitly so that tests can substitute their own.

### Trace the example

Two handlers subscribe to `"paid"`: one prints a receipt and one appends to the list `audit`. The bus stores them in a dictionary under the event name, in that order.

The loop runs twice. With `Regular()`, `Checkout.pay(50.0)` asks the strategy for the price and gets `50.0`, then publishes. The bus calls both handlers before `pay` returns, so the receipt line is printed first and the `print` in the loop second, showing `50.0`. With `PercentOff(20)`, the strategy returns `round(50.0 * 0.8, 2)`, which is `40.0`. `Checkout` contains no pricing arithmetic and no printing. After the loop, `audit` holds `['paid 50.0', 'paid 40.0']`.

Defining `Circle` and `Square` earlier triggered `__init_subclass__` twice, filling the registry with the keys `circle` and `square`. `Shape.create("circle", 2)` looks up the class and calls it: the area is `round(3.14159 * 4, 2)`, printed as `12.57`. The square's area is `4`.

`Shape.create("hexagon", 1)` finds no key. The `KeyError` is converted into a `ValueError` whose message lists the known kinds, which is more use to the caller than the bare key.
