### Has-a with delegation

```py
class Engine:
    def __init__(self, horsepower: int):
        self.horsepower = horsepower
        self.running = False

    def start(self) -> str:
        self.running = True
        return f"{self.horsepower}hp engine started"

class Car:
    def __init__(self, model: str, engine: Engine):    # the part is passed in
        self.model = model
        self.engine = engine                           # Car has an Engine

    def start(self) -> str:
        return f"{self.model}: {self.engine.start()}"  # delegate
```

`Car` does not inherit from `Engine` and does not create one. It stores the engine it is given and forwards `start()` to it. Any object with a `start()` method can take the engine's place, because Python checks for the method only when the call runs.

### Swappable strategies

Python functions are objects, so a strategy with one operation can be a callable:

```py
class PriceCalculator:
    def __init__(self, discount=lambda price: price):
        self.discount = discount
    def total(self, price): return self.discount(price)

black_friday = PriceCalculator(lambda p: p * 0.7)
```

A `lambda` is a small unnamed function. The default strategy returns the price unchanged; the second calculator multiplies it by `0.7`.

### Automatic delegation with `__getattr__`

Python calls `__getattr__` only when normal attribute lookup has failed, so a wrapper can use it to forward every unknown name to the object it holds. It saves writing forwarding methods, and it hides the wrapper's real interface from readers and from editor tools. Prefer explicit methods unless the wrapped interface is large.

### Trace the example

`mallard` is built with a `FlyWithWings` object and a lambda that returns `"Quack!"`. `rubber` is built with `CannotFly` and a different lambda. Both are plain `Duck` objects; no subclass of `Duck` exists.

In the loop, `duck.perform_fly()` calls `self.fly_behaviour.fly()` on whichever object that duck holds, and `duck.quack()` calls the stored function. The output is `Mallard flaps its wings and says Quack!` and `Rubber duck can't fly and says Squeak!`.

`rubber.fly_behaviour = RocketPowered()` replaces one attribute. The next `perform_fly()` on the same object reports that the rubber duck now zooms on a rocket. With inheritance this change would have required building a new object of another class.

The last two lines build two cars. The first receives `Engine(300)` and prints `Roadster: 300hp engine started`. The second receives a `FakeEngine`, which shares no base class with `Engine` and has the same `start()` method, and prints `Test car: pretend engine started`. `Car` is identical in both.
