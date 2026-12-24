### Members and `this`

```c++
class Counter {
public:
    void increment() { ++count; ++total; }        // means ++this->count
    int get() const { return count; }             // const: promises not to modify *this
    static int total;                              // declared here
    static void reset_total() { total = 0; }      // no 'this' inside
private:
    int count = 0;
};
int Counter::total = 0;                            // defined once in a .cpp file (or `static inline int total = 0;` since C++17)
```

Inside a member function, the name `count` means `this->count`, and `this` has the type `Counter*`, a pointer to the object the function was called on. In a `const` member function its type is `const Counter*`, which is how the compiler knows to reject changes. `static` members exist once, without any object, and are reached through the class name: `Counter::total`, `Counter::reset_total()`.

### What the compiler generates

A member function is compiled into an ordinary function with one extra first parameter:

```c++
// what you write                  // roughly what the compiler generates
void Counter::increment();         void Counter_increment(Counter* this);
a.increment();                     Counter_increment(&a);
```

The function's machine code exists once in the program, not once per object. That is why methods take no space inside objects: `sizeof(Counter)` is the size of its one `int`.

### Trace the example

`Temperature a(21.5)` runs the constructor: `celsius_` is `21.5` and the static `readings_taken` goes from `0` to `1`. `Temperature::from_fahrenheit(212)` is called on the class, computes `(212 - 32) * 5 / 9 = 100`, and constructs the result, so the counter reaches `2`.

`show` takes a `const Temperature&`: a reference, so no copy is made, and `const`, so only `const` methods may be called through it. `show(a)` prints `21.5 C = 70.7 F` and `show(b)` prints `100 C = 212 F`. Remove the `//` from `t.warm_by(1);` and g++ stops with `error: passing 'const Temperature' as 'this' argument discards qualifiers`. Read it as: `warm_by` wants a `this` it can modify, and `t` is constant.

`a.warm_by(2.5)` is called on the non-const `a` and raises `celsius_` to `24`, so the third line is `24 C = 75.2 F`. The last line prints `sizeof(Temperature) = 8`: the one `double`. The static counter is stored elsewhere and the member functions are not stored in the object at all.

Mark every method that does not change the object as `const`. It lets the method be used through `const` references, which is the normal way to pass an object you only read.
