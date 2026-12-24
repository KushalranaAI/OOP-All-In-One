### Public inheritance and constructor chaining

```c++
class Animal {
public:
    explicit Animal(std::string name) : name_(std::move(name)) {}
    virtual ~Animal() = default;                       // virtual in every base class
    virtual std::string speak() const { return "..."; }
    std::string describe() const { return name_ + " says " + speak(); }
protected:
    std::string name_;
};

class Dog : public Animal {
public:
    Dog(std::string name, std::string breed) : Animal(std::move(name)), breed_(std::move(breed)) {}
    std::string speak() const override { return "Woof"; }    // override is checked by the compiler
private:
    std::string breed_;
};
```

`: public Animal` declares the parent. `public` inheritance is the form that means "is a"; the `private` form means "is implemented using" and is rare. The base part is constructed first, by the call `Animal(std::move(name))` in the initialiser list, then the members, then the constructor body. Destruction runs in the reverse order. `using Animal::Animal;` in a subclass inherits the parent's constructors without retyping them.

Two keywords protect you. `virtual` on the destructor makes `delete` through an `Animal*` run the destructor of the real class. `override` asks the compiler to confirm that the function replaces a virtual function of the parent, which catches a misspelt name or a missing `const`.

### Memory layout and multiple inheritance

A `Dog` object contains an `Animal` part at its start, followed by `Dog`'s own members. A class with virtual functions also holds one hidden pointer, the **vptr**, which lesson 7 explains. With two parents that share a base, the object contains two copies of that base unless both parents inherit it with `virtual`, as in `class B : virtual public A`.

### Trace the example

The lines under `building:` show construction order. `Animal("Generic")` prints one line. For `Dog("Rex", "beagle")` the `Animal` constructor runs first and prints `Animal part of Rex built`, and only then does the `Dog` body print `Dog part built`. `Puppy` uses the constructor it inherited from `Dog`, so the same two lines appear for `Bit`.

The vector stores `std::unique_ptr<Animal>`, so the loop sees only the type `Animal`. `describe()` and `speak()` are virtual, so each call runs the version of the object's real class: `Generic says ...`, then `Rex says Woof (a beagle)`, where `Dog::describe` calls `Animal::describe` by name and adds the breed, then `Bit says Yip (a corgi)`.

`dynamic_cast<Dog*>(a)` asks at run time whether the object behind an `Animal*` is a `Dog` or a subclass of it. It returns a null pointer if not. Here the object is a `Puppy`, so the cast succeeds and `d->speak()` prints `Yip`.

The sizes confirm the layout with GCC on a 64-bit system: `Animal` is 40 bytes (an 8-byte vptr and a 32-byte string) and `Dog` is 72, the `Animal` part plus the second string.
