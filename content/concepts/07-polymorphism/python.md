### Every call is looked up at run time

```py
class Shape:
    def area(self) -> float:
        raise NotImplementedError

class Circle(Shape):
    def __init__(self, r): self.r = r
    def area(self): return 3.14159 * self.r ** 2

class Square(Shape):
    def __init__(self, s): self.s = s
    def area(self): return self.s ** 2

shapes: list[Shape] = [Circle(1), Square(2)]
print(sum(s.area() for s in shapes))
```

Python has no `virtual` keyword because it has no other kind of call. `s.area()` searches the class of `s` and then its parents for the name `area`, every time. The base class here raises `NotImplementedError` so that a subclass that forgets to override fails with a clear message.

### Duck typing: no base class required

```py
class Hexagon:                   # does not inherit from Shape
    def __init__(self, s): self.s = s
    def area(self): return 3 * 3 ** 0.5 / 2 * self.s ** 2

shapes.append(Hexagon(1))        # still works: it has .area()
```

The annotation `list[Shape]` is a hint for tools and is not checked when the program runs. `typing.Protocol` lets a type checker verify duck typing before the program runs (lesson 8).

### No overloading

A second `def` with the same name replaces the first. For different behaviour by argument, use default values, `*args`, or `functools.singledispatch`, which picks an implementation from the type of the first argument. Operators are dispatched the same way as methods: `+` works on numbers, strings and lists because each type defines `__add__` (lesson 10).

### Trace the example

The list holds a `Circle(1)`, a `Rectangle(2, 3)` and a `Hexagon(1)`. On each pass of the loop, `s.area()` is looked up on a different class: `math.pi * 1 ** 2` gives `3.142`, `2 * 3` gives `6.000`, and `3 * sqrt(3) / 2 * 1 ** 2` gives `2.598`. `Hexagon` is not a `Shape`, and the loop cannot tell. The total is `3.14159 + 6 + 2.59808`, printed as `11.74`.

`describe` is a `singledispatch` function with three implementations. `describe(42)` matches the one registered for `int`. `describe([1, 2])` matches `list` and prints `a list of 2`. `describe(3.5)` is a `float`, for which nothing is registered, so the original function runs and prints `something: 3.5`.

The last line applies `+` to three pairs of operands. Each pair has a different type, so a different `__add__` runs: integer addition gives `3`, string joining gives `ab`, and list joining gives `[1, 2]`.
