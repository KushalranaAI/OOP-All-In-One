### Defining and creating

```py
class Dog:
    species = "Canis familiaris"            # class attribute (shared)

    def __init__(self, name: str, age: int):
        self.name = name                    # instance attributes (per object)
        self.age = age

rex = Dog("Rex", 3)                         # call the class to get a new object
```

### What the call does

`Dog("Rex", 3)` is handled in two steps. Python first calls `Dog.__new__`, which allocates an empty `Dog` object on the heap. It then calls `Dog.__init__` with that object as `self` and your arguments after it.

Each object carries a pointer to its class (`rex.__class__ is Dog`) and its own table of attributes (`rex.__dict__` is `{'name': 'Rex', 'age': 3}`). A variable never contains an object, only a reference to one. `id(rex)` returns the object's identity, which in CPython is its memory address. `is` compares identities; `==` compares values, and for a class that does not define equality it falls back to comparing identities.

### Dataclasses

```py
from dataclasses import dataclass

@dataclass
class Point:
    x: float
    y: float          # __init__, __repr__ and __eq__ are generated for you
```

`@dataclass` reads the annotated names and writes the constructor, a readable text form and a value comparison. `Point(1, 2) == Point(1, 2)` is `True` although the two are different objects.

### Trace the example

`rex = Dog("Rex", 3)` and `pip = Dog("Pip", 1)` create two objects. `alias = rex` creates no object: it binds a second name to the first one. The program then has three names and two dogs.

`rex.bark()` and `pip.bark()` run the same function with a different `self`, giving `Rex says woof | Pip says woof`. `rex.__dict__` prints `{'name': 'Rex', 'age': 3}`: only instance attributes, because `species` and `bark` are stored on the class. `alias is rex` is `True` (one object, two names) and `pip is rex` is `False`.

`alias.age = 4` changes the one object both names refer to, so `rex.age` prints `4`. The last line reads `species` through `rex`, through `pip` and through `Dog`; all three find the same string on the class, so the result is `True`.
