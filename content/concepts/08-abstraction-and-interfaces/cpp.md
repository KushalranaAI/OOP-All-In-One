### Pure virtual functions

```c++
class Shape {                          // abstract: has a pure virtual function
public:
    virtual ~Shape() = default;
    virtual double area() const = 0;   // "= 0": no implementation here
    std::string describe() const { return "area " + std::to_string(area()); }
};

Shape s;                               // error: cannot declare variable 's' to be of abstract type 'Shape'
```

`= 0` leaves the vtable slot for `area` without a function of this class to point to. A subclass fills the slot by overriding. Until every pure virtual function has been overridden the class remains abstract, and the compiler rejects any attempt to create an object of it. Pointers and references to an abstract class are allowed, and are how you use it.

### Interfaces

C++ has no `interface` keyword. An interface is a class with only pure virtual functions and a virtual destructor:

```c++
class Notifier {
public:
    virtual ~Notifier() = default;
    virtual void send(const std::string& message) = 0;
};

class OrderService {
public:
    explicit OrderService(Notifier& n) : notifier_(n) {}       // depends on the abstraction
    void place_order() { notifier_.send("order placed"); }
private:
    Notifier& notifier_;
};
```

`OrderService` holds a reference, so the notifier must outlive the service. A class may implement several interfaces through multiple inheritance, which is the safe and common use of that feature.

### Compile-time interfaces (C++20 concepts)

```c++
template <typename T>
concept HasArea = requires(const T& t) { { t.area() } -> std::convertible_to<double>; };
double twice(const HasArea auto& s) { return 2 * s.area(); }
```

A concept names a requirement on a type. `twice` accepts any type whose `area()` returns something convertible to `double`, with no inheritance and no virtual call. For a type that does not qualify, g++ reports `constraints not satisfied` and names the expression that failed.

### Trace the example

`Square sq(3)` is allowed because `Square` overrides `area`. `sq.describe()` runs the function inherited from `Shape`, which calls the virtual `area()` and gets `9`. `std::to_string` formats a `double` with six decimals, so the line is `Square: area 9.000000`.

`OrderService(email)` binds the reference `notifier_` to an `EmailNotifier`. `place_order("book")` makes a virtual call to `send`, which prints `  email: order placed: book`. The second service is bound to a `FakeNotifier`, whose `send` pushes the text into the vector `sent`. The last line reads the vector and prints `1 message(s): order placed: pen`.

Remove the `//` from `Shape s;` and the build fails with the error shown in the comment.
