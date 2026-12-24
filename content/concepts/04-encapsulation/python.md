### Conventions, mangling and properties

```py
class Account:
    def __init__(self, owner: str):
        self.owner = owner            # public
        self._history = []            # internal by convention; subclasses may use it
        self.__balance = 0            # stored as self._Account__balance

    @property
    def balance(self) -> int:         # read-only view
        return self.__balance

    def deposit(self, amount: int) -> None:
        if amount <= 0:
            raise ValueError("deposit must be positive")
        self.__balance += amount
        self._history.append(("deposit", amount))
```

Python does not block access to anything. `_history` tells readers and code checkers that the attribute is internal, and tools such as linters report uses of it from outside the class. `__balance` is rewritten by the compiler to `_Account__balance` wherever it appears inside the body of `Account`. `@property` makes `acct.balance` run the method, and because no setter is defined, assignment fails.

### A validating setter

```py
@property
def age(self) -> int:
    return self._age

@age.setter
def age(self, value: int) -> None:
    if not 0 <= value <= 150:
        raise ValueError("age out of range")
    self._age = value
```

With the setter in place, `person.age = 200` runs the check and raises, while callers keep writing plain attribute syntax. For values that must never change after creation, `@dataclass(frozen=True)` makes every assignment raise `FrozenInstanceError`.

### Trace the example

`Savings("Ada")` runs the inherited `__init__`. The object's attribute table now holds three keys: `owner`, `_history` and `_Account__balance`, the mangled form of `__balance`.

`acct.deposit(100)` passes the check and raises the balance to `100`. `acct.balance` runs the property and prints `balance: 100`. The assignment `acct.balance = 1_000_000` raises `AttributeError: property 'balance' of 'Savings' object has no setter`, which the example catches and prints. `acct.deposit(-5)` fails the check, so `ValueError` is raised before the balance is touched.

`acct.peek()` is the instructive line. The method is written inside `Savings`, so its `self.__balance` was rewritten to `self._Savings__balance`. No such attribute exists, and the output is `AttributeError: 'Savings' object has no attribute '_Savings__balance'`. Mangling hid the parent's attribute from the subclass.

The last two lines show the limit of that protection: `"_Account__balance" in acct.__dict__` is `True`, and `acct._Account__balance` returns `100` to any code that spells out the mangled name.
