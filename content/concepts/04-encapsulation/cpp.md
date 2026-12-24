### Access specifiers

```c++
class Account {
public:                                   // the interface
    explicit Account(std::string owner) : owner_(std::move(owner)) {}
    void deposit(int amount) {
        if (amount <= 0) throw std::invalid_argument("deposit must be positive");
        balance_ += amount;
    }
    int balance() const { return balance_; }

protected:                                // for subclasses
    void log(const std::string& line) { history_.push_back(line); }

private:                                  // the implementation
    std::string owner_;
    int balance_ = 0;
    std::vector<std::string> history_;

    friend void audit(const Account&);    // a specific outside function allowed in
};
```

A label such as `private:` applies to every member after it until the next label. Members of a `class` are private until a label says otherwise, and members of a `struct` are public; that default is the only difference between the two keywords. A `friend` declaration names one function or class that receives full access. Use it for a helper that is logically part of the class but cannot be a member, such as an output operator.

### Const for read-only access

To let callers look at internal data without copying it or changing it, return a `const` reference from a `const` method: `const std::string& owner() const { return owner_; }`. The caller gets the real string, and the compiler rejects any attempt to modify it through that reference.

### Trace the example

`Savings s("Ada")` uses the constructor that `Savings` inherits from `Account`. `s.deposit(100)` passes the check, raises `balance_` to `100` and calls the protected `log`, which adds one line to `history_`. The first output line is `balance: 100`.

`s.deposit(-5)` throws `std::invalid_argument` before any member changes, and the handler prints `rule enforced: deposit must be positive`. `s.log_size()` is a `Savings` method that calls the protected `entries()`. That compiles because subclasses may use protected members, and it prints `1`.

`audit(s)` is not a member of `Account`, yet it prints the private `owner_`, because the class declared it a `friend`. `s.same_balance_as(other)` reads `other.balance_`, a private member of a different object. That is legal because access is granted per class, and it prints `true` since both balances are `100`.

The two commented lines are the ones the compiler refuses. Enable either and g++ reports `error: 'int Account::balance_' is private within this context`. The first is inside `Savings`, which shows that a subclass has no access to private members of its parent.
