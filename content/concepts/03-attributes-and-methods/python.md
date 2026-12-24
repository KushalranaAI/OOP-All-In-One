### Instance and class attributes

```py
class Counter:
    total = 0                          # class attribute

    def __init__(self):
        self.count = 0                 # instance attribute

    def increment(self):
        self.count += 1
        Counter.total += 1             # or type(self).total += 1
```

`total` is created once, when the `class` statement runs, and is stored on the class. `count` is created each time `__init__` runs and is stored on that instance. Writing `self.total += 1` here would read the class attribute and then create a new instance attribute called `total`, leaving the shared value unchanged. Assign class data through the class.

### Three kinds of methods

```py
class Temperature:
    def __init__(self, celsius): self.celsius = celsius

    def fahrenheit(self):                   # instance method: needs an object
        return self.celsius * 9 / 5 + 32

    @classmethod
    def from_fahrenheit(cls, f):            # class method: receives the class
        return cls((f - 32) * 5 / 9)

    @staticmethod
    def is_freezing(celsius):               # static method: receives nothing extra
        return celsius <= 0
```

A line starting with `@` above a function is a **decorator**: it passes the function through another function that changes how it behaves. `@classmethod` makes the first argument the class instead of the instance, and calling `cls(...)` rather than `Temperature(...)` means a subclass gets an object of its own type back. `@staticmethod` removes the automatic first argument. `@property` turns a method into something read like an attribute, without parentheses.

`self` is a convention, not a keyword. The first parameter receives the instance whatever you name it, and every Python programmer expects the name `self`.

### Trace the example

`Temperature(21.5)` runs `__init__`: `celsius` becomes `21.5` and the class attribute `readings_taken` goes from `0` to `1`. `Temperature.from_fahrenheit(212)` receives `cls = Temperature`, computes `(212 - 32) * 5 / 9 = 100.0` and calls `cls(100.0)`, which runs `__init__` a second time, so `readings_taken` is `2`.

Reading `a.fahrenheit` runs the property: `21.5 * 9 / 5 + 32 = 70.7`. `Temperature.is_freezing(-3)` needs no instance and returns `True`.

`Temperature.describe(a)` prints the same text as `a.describe()` would, because that is the call Python makes for you. `detached = a.describe` stores a bound method; calling `detached()` later still prints `21.5 °C` because the bound method holds a reference to `a`.

The last two lines show the trap. `a.readings_taken = 999` creates an instance attribute on `a` only. The class value is still `2`, and `a` now reports `999` because the instance is checked first.
