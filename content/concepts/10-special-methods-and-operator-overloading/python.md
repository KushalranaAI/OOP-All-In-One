### The dunder methods you will use most

```py
from functools import total_ordering

@total_ordering                          # fills in <=, >, >= from __eq__ and __lt__
class Money:
    def __init__(self, cents: int, currency: str = "USD"):
        self.cents, self.currency = cents, currency

    def __repr__(self): return f"Money({self.cents}, {self.currency!r})"   # for developers
    def __str__(self):  return f"{self.cents / 100:.2f} {self.currency}"   # for users

    def __eq__(self, other):
        if not isinstance(other, Money):
            return NotImplemented          # let Python try the other operand
        return (self.cents, self.currency) == (other.cents, other.currency)

    def __hash__(self): return hash((self.cents, self.currency))
    def __lt__(self, other): return self.cents < other.cents
    def __add__(self, other): return Money(self.cents + other.cents, self.currency)
    def __bool__(self): return self.cents != 0
```

`__repr__` should return text a developer can paste back into Python to rebuild the object; `__str__` returns what a user should read. Equality and the hash are built from the same tuple, which keeps them consistent. Storing the amount as an integer number of cents avoids the rounding errors of floating-point arithmetic.

| You write | Python calls |
|---|---|
| `len(x)`, `x[i]`, `i in x` | `__len__`, `__getitem__`, `__contains__` |
| `for v in x` | `__iter__` (then `__next__` on the result) |
| `x(...)` | `__call__` |
| `with x:` | `__enter__` / `__exit__` |
| `3 + x` when `int` cannot add it | `x.__radd__(3)` |

`@dataclass(order=True, frozen=True)` generates `__init__`, `__repr__`, `__eq__`, the ordering methods and `__hash__` from the field list.

### Trace the example

`coffee` is 350 cents and `cake` is 425. `print` uses `__str__` and shows `3.50 USD`; `repr(coffee)` shows `Money(350, 'USD')`.

`coffee + cake` calls `__add__`, which first runs `_check` to confirm both are USD and then returns a new `Money(775)`, printed as `7.75 USD`. `coffee * 3` calls `__mul__` and gives `10.50 USD`. `coffee < cake` calls `__lt__` and is `True`. `coffee >= cake` has no method of its own; `total_ordering` built it from `__lt__` and `__eq__`, and it is `False`.

`Money(350) == coffee` is `True` through `__eq__`, and `is` reports `False` because they are two objects. The set `{Money(350), coffee, cake}` contains 2 elements: the first two have equal hashes and compare equal, so the set keeps one.

`Wallet` defines four container methods. `len(wallet)` is `3`, `wallet[0]` is the coffee, and `cake in wallet` is `True`. `sum(wallet)` starts with `0 + coffee`; `int` returns `NotImplemented`, so Python calls `coffee.__radd__(0)`, which returns `coffee`, and the rest are `Money` additions: `8.75 USD`. `sorted` uses `__lt__`.

`bool(Money(0))` calls `__bool__` and is `False`. The final addition mixes USD and EUR, and `_check` raises `ValueError: can't mix USD and EUR`.
