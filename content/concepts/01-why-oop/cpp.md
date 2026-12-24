### Objects without overhead

C++ supports several styles in one language: C-style procedural code, generic code with templates, and OOP. Its classes are designed to cost nothing you did not ask for. A class with no `virtual` functions is laid out in memory exactly like a C struct with the same fields, and a method call compiles to a plain function call with the object's address passed as a hidden argument named `this`.

```c++
int x = 42;          // an int is not a class object in C++: 4 bytes, no methods
std::string s{"hi"}; // a std::string is a class object (size(), append() and more)
```

Every member and its type is declared in the class, and the compiler checks every use. Calling a method that does not exist, or touching a member you are not allowed to touch, is a **compile error**: the build stops and no program is produced. The keywords `public:` and `private:` inside a class mark which members outside code may use.

### Trace the example

The program below does the same job twice. Follow the value of the balance.

`RawAccount raw{100}` creates a struct whose one member, `balance`, is public and holds `100`. The free function `withdraw(raw, 30)` receives the struct by reference (the `&` means it works on the caller's object, not a copy) and lowers the balance to `70`. Then `raw.balance = -9999` compiles and runs, because nothing restricts a public member. The first line printed is `procedural balance: -9999`.

`Account acct("Ada", 100)` runs the constructor, which fills `owner_` with `"Ada"` and `balance_` with `100`. `acct.withdraw(30)` tests `30 > 100`, false, and lowers `balance_` to `70`. `acct.withdraw(500)` tests `500 > 70`, true, and throws `std::runtime_error` before subtracting. The `catch` block receives the exception and prints `refused: insufficient funds`. The last line calls the two read-only methods and prints `Ada has 70`.

Now look at the commented line `acct.balance_ = -9999;`. If you remove the `//`, g++ refuses to build the program with `error: 'int Account::balance_' is private within this context`. The rule is enforced before the program exists, which is the strongest guarantee of the three languages.
