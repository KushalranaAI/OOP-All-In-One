### Subclassing, super() and overriding

```py
class Animal:
    def __init__(self, name: str):
        self.name = name

    def speak(self) -> str:
        return "..."

    def describe(self) -> str:
        return f"{self.name} says {self.speak()}"     # calls the overridden speak on subclasses

class Dog(Animal):
    def __init__(self, name: str, breed: str):
        super().__init__(name)                       # initialise the Animal part
        self.breed = breed

    def speak(self) -> str:                          # override
        return "Woof"
```

The parent is named in parentheses after the class name. `super()` returns a helper object that looks names up starting from the class after the current one in the MRO of `self`. With one parent that is the parent; with several it is whatever the linearisation puts next. Every class inherits from `object` in the end, which is where default methods such as `__repr__` and `__eq__` come from. `Dog.__mro__` shows the exact search order, and `isinstance(rex, Animal)` is `True` for an instance of any subclass.

### Multiple inheritance and mixins

```py
class JsonMixin:
    def to_json(self) -> str:
        import json
        return json.dumps(self.__dict__)

class Dog(JsonMixin, Animal):     # a small mixin class adds one capability
    ...
```

List the mixin first so that its methods are found before the main parent's. If the bases cannot be ordered consistently, the `class` statement itself fails with `TypeError: Cannot create a consistent method resolution order (MRO)`.

### Trace the example

`Animal("Generic").describe()` finds `describe` on `Animal`, which calls `self.speak()`, also found on `Animal`: `Generic says ...`.

`Dog("Rex", "beagle")` runs `Dog.__init__`. Its first line calls `Animal.__init__` through `super()`, which sets `name`; then `breed` is set. `describe()` is found on `Dog`. It calls `super().describe()`, which runs the `Animal` version with the same `self`. Inside it, `self.speak()` starts searching at `Dog` again and returns `"Woof"`. The parent returns `Rex says Woof` and the override appends ` (a beagle)`.

`Puppy` defines only `speak`. Construction uses `Dog.__init__`. `describe()` is not on `Puppy`, so the `Dog` version runs, then the `Animal` version, and `self.speak()` starts at `Puppy`: `Bit says Yip (a corgi)`.

The last line prints the MRO of `D` as `D, B, C, A, object`. Looking up `hello` checks `D` (absent), `B` (absent), then `C`, which has it. The result is `C`.
