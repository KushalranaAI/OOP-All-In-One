### Virtual functions and the vtable

```c++
class Shape {
public:
    virtual ~Shape() = default;
    virtual double area() const = 0;              // pure virtual (see lesson 8)
};
class Circle : public Shape {
public:
    explicit Circle(double r) : r_(r) {}
    double area() const override { return 3.14159 * r_ * r_; }
private:
    double r_;
};

std::vector<std::unique_ptr<Shape>> shapes;       // pointers or references, never values
for (const auto& s : shapes) total += s->area();  // dynamic dispatch through the vtable
```

Each class with virtual functions gets one vtable, and each object of the class holds a vptr to it. `s->area()` loads the vptr, loads the address stored in the slot for `area`, and calls it. The `= 0` makes the function **pure virtual**: `Shape` declares it and supplies no body, so `Shape` itself cannot be instantiated.

### Static and dynamic binding

A non-virtual call is decided at compile time from the declared type of the variable. A virtual call made through a pointer or a reference is decided at run time from the real type of the object. A value cannot be polymorphic: a variable of type `Shape` has room for a `Shape` only, so copying a subclass object into a concrete base type keeps the base part and drops the rest.

### Compile-time polymorphism

```c++
template <typename T>
double total_area(const std::vector<T>& shapes) {   // any T with .area(), checked at compile time
    double sum = 0;
    for (const auto& s : shapes) sum += s.area();
    return sum;
}
void print(int x);           // overloads: chosen by argument types
void print(const std::string& s);
```

### Trace the example

The vector holds two `unique_ptr<Shape>`. In the loop, `s->name()` and `s->area()` are virtual, so the first pass runs the `Circle` versions and prints `Circle area = 3.14159`, and the second runs the `Rectangle` versions and prints `Rectangle area = 6`. The total is `9.14159`.

Next, `Shape& ref = c;` gives a `Circle` object a second name whose declared type is `Shape&`. `ref.name()` is virtual and prints `Circle`. `ref.kind()` is not virtual, so the compiler chooses `Shape::kind` from the declared type and prints `shape`. `c.kind()` has the declared type `Circle` and prints `round shape`. One object gave two answers to the same call. That is hiding, and it is why a function meant to be overridden must be `virtual`.

`area_of(Hexagon{1})` instantiates the template with `T = Hexagon`. `Hexagon` has no base class and no vtable; the compiler only requires that `thing.area()` compiles, and prints `2.59808`. Pass a type without `area()` and the build fails with `has no member named 'area'`.

The final two calls choose between the `print` overloads from the argument type: `an int: 42` and `a string: hi`.
