### Value members: the part lives inside the whole

```c++
class Engine {
public:
    explicit Engine(int hp) : hp_(hp) {}
    std::string start() { running_ = true; return std::to_string(hp_) + "hp engine started"; }
private:
    int hp_;
    bool running_ = false;
};

class Car {
public:
    Car(std::string model, int hp) : model_(std::move(model)), engine_(hp) {}   // members built in order
    std::string start() { return model_ + ": " + engine_.start(); }             // delegation
private:
    std::string model_;
    Engine engine_;                         // composition: destroyed together with the Car
};
```

`engine_` is part of the memory of every `Car`. Members are constructed in the order they are declared in the class, before the constructor body runs, and destroyed in reverse order after the destructor body. `Engine` has no default constructor, so `engine_(hp)` in the initialiser list is required.

### Owning a polymorphic part

```c++
class Duck {
public:
    explicit Duck(std::unique_ptr<FlyBehaviour> fly) : fly_(std::move(fly)) {}
    void set_fly(std::unique_ptr<FlyBehaviour> fly) { fly_ = std::move(fly); }   // swap at run time
    std::string perform_fly() const { return fly_->fly(); }
private:
    std::unique_ptr<FlyBehaviour> fly_;     // owns it; deleted automatically
};
```

A value member cannot hold a subclass object, so a replaceable part is held through a pointer. The member type states the relationship:

| Member type | Use when |
|---|---|
| `Engine engine_;` | the part is always there and has a fixed type |
| `std::unique_ptr<Base>` | exclusive ownership of a polymorphic or optional part |
| `std::shared_ptr<T>` | ownership is shared by several objects (rare) |
| `T&` / `T*` | non-owning access to something that outlives you |
| `std::function<R(Args)>` | a strategy with one operation (any callable) |

### Trace the example

`mallard` receives a `FlyWithWings` on the heap, owned by its `unique_ptr`, and a lambda stored in a `std::function`. `perform_fly()` makes a virtual call through the pointer and `quack()` calls the stored function: `Mallard flaps its wings and says Quack!`. The rubber duck prints `Rubber duck can't fly and says Squeak!`.

`rubber.set_fly(std::make_unique<RocketPowered>())` move-assigns a new pointer into `fly_`. The assignment deletes the `CannotFly` object the member owned before. The next call prints `after the upgrade: Rubber duck zooms on a rocket`.

The inner block shows the lifetimes of a value member. Constructing `car` prints `Engine built` and then `Car built`: the member comes first. At the closing brace the order reverses, `Car destroyed` and then `Engine destroyed`. The engine never exists without its car, which is composition in the strict sense.
