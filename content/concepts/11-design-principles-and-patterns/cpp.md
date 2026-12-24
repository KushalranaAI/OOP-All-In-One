### Strategy, Observer and Factory in modern C++

```c++
// Strategy: std::function holds any callable
double checkout(double total, const std::function<double(double)>& pricing) { return pricing(total); }

// Observer
class Store {
public:
    void subscribe(std::function<void(const std::string&)> fn) { listeners_.push_back(std::move(fn)); }
    void sell(const std::string& item) { for (auto& fn : listeners_) fn("sold " + item); }
private:
    std::vector<std::function<void(const std::string&)>> listeners_;
};

// Factory returning an owning pointer to the base
std::unique_ptr<Shape> make_shape(const std::string& kind, double size) {
    if (kind == "circle") return std::make_unique<Circle>(size);
    if (kind == "square") return std::make_unique<Square>(size);
    throw std::invalid_argument("unknown shape: " + kind);
}
```

`std::function<double(double)>` can store any callable with that signature: a free function, a lambda, or an object with `operator()`. Use it for a strategy or a listener with one operation, and a class with virtual functions when the strategy needs several. The factory returns `std::unique_ptr<Shape>`, which tells the caller two things in the type: the object is some subclass of `Shape`, and the caller now owns it.

### Singleton, if you must

```c++
Config& config() {
    static Config instance;   // created on first use, thread-safe since C++11
    return instance;
}
```

A `static` local variable is initialised the first time execution reaches it and lives until the program ends. It is the least error-prone way to write a singleton, and it is still global state. Passing a `Config&` to the classes that need it keeps their dependencies visible.

### Trace the example

Two lambdas subscribe to the bus. The first prints a receipt. The second captures the vector `audit` by reference (`[&audit]`) and appends to it.

The loop visits `regular` and `sale` through `const PricingStrategy*`. `Checkout(*s, bus).pay(50.0)` makes a virtual call to `price`, getting `50` and then `50 * (1 - 20 / 100.0)`, which is `40`. `pay` publishes before it returns, so each receipt line comes before the line with the strategy's name. `audit.size()` is `2`.

`make_shape` in the example uses a `static const std::map` from names to lambdas that build each class, a registry, instead of an `if` chain. `make_shape("circle", 2)` returns a `Circle` whose `area()` is `3.14159 * 2 * 2`, printed as `12.5664`; the square's is `4`.

`make_shape("hexagon", 1)` finds nothing in the map and throws `std::invalid_argument`, which the last block catches and prints.

Note the lifetimes: `Checkout` stores references to the strategy and the bus, so both must outlive it. Here all three live in `main`.
