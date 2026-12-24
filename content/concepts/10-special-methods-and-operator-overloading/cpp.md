### Operators are functions with reserved names

```c++
class Money {
public:
    explicit Money(long cents) : cents_(cents) {}
    Money operator+(const Money& other) const { return Money(cents_ + other.cents_); }   // new object
    Money& operator+=(const Money& other) { cents_ += other.cents_; return *this; }     // in place
    bool operator==(const Money&) const = default;                                      // C++20
    auto operator<=>(const Money&) const = default;                                     // <, <=, >, >= (C++20)
    friend std::ostream& operator<<(std::ostream& os, const Money& m) {
        return os << m.cents_ / 100 << "." << (m.cents_ % 100 < 10 ? "0" : "") << m.cents_ % 100;
    }
private:
    long cents_;
};
```

`operator+` is `const` and returns a new `Money` by value. `operator+=` modifies the object and returns `*this` by reference so that calls can be chained. A common arrangement is to write `+=` first and implement `+` by copying the left operand and applying `+=` to the copy, which keeps the arithmetic in one place. `= default` asks the compiler to generate a member-by-member comparison.

The output operator cannot be a member of `Money`, because its left operand is the stream. It is a free function, declared `friend` so that it may read `cents_`. It returns the stream, which is what lets `std::cout << a << b` chain.

You can also overload `operator[]` for indexing, `operator()` to make an object callable, and conversions such as `explicit operator bool`. A class that provides `begin()` and `end()` returning iterators works in a range-based `for`. A few operators cannot be overloaded: `.`, `::`, `?:` and `sizeof`.

### Special member functions

The constructor, destructor, copy and move constructors, and the copy and move assignment operators are the special functions that every C++ class has, written by you or generated. Lesson 5 covers them. Follow the rule of zero and let members such as `std::vector` supply correct versions.

### Trace the example

`coffee + cake` calls `operator+`, which copies `coffee`, applies `+=` with `cake`, and returns `Money(775)`. Sending it to `std::cout` calls `operator<<`, which prints `775 / 100`, a dot, and `775 % 100` padded to two digits: `7.75 USD`. `coffee * 3` gives `10.50 USD`.

`coffee < cake` is rewritten by the compiler in terms of the defaulted `operator<=>`, which compares `cents_`: `true`. `coffee == Money(350)` uses the defaulted `operator==`: `true`.

The range-based `for` over `wallet` calls `wallet.begin()` and `wallet.end()`, and the loop body applies `+=` three times: `350 + 425 + 100` is `8.75 USD`. `wallet[0]` calls `operator[]`.

`std::sort` orders the copied vector with `<`, again through `operator<=>`, so the front is `1.00 USD` and the back is `4.25 USD`. The last line needs `static_cast<bool>` because the conversion is `explicit`; `Money(0)` converts to `false`.
