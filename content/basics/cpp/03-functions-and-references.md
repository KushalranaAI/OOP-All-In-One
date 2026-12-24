---
title: Functions, references and const
order: 3
summary: Declaring functions, pass-by-value vs pass-by-reference, const references, overloading and lambdas.
---

Lesson 1 showed that a C++ variable is the object itself and that assignment copies. The same rule applies when you pass a value to a function, so a careless signature copies a million-element container on every call. This lesson covers how functions are declared and called, and the two tools that control copying: **references** and `const`.

## Functions declare their types

A **function** is a named block of code that receives inputs and returns one result. Its first line, the **signature**, states the return type, the name and the type of every **parameter**: `int square(int x)`. The compiler checks every call against the signature, so passing the wrong number of **arguments** (the values in the call), or a type that cannot be converted, is an error at build time and not a surprise at run time. A function that returns nothing has the return type `void`. The compiler reads a file from top to bottom, so a function must be declared above the first line that calls it.

Two features reduce repetition. A **default argument**, `greeting = "Hello"`, is used when the caller leaves that argument out. **Overloading** lets several functions share one name as long as their parameter types differ; the compiler picks the version whose parameters best match the argument types, and that choice is made at compile time. Each call gets a new **stack frame**, a block of memory that holds the function's parameters and local variables. The frame is released when the function returns, which is why local variables cease to exist at that point.

```cpp
#include <iostream>
#include <string>

std::string greet(const std::string& name, const std::string& greeting = "Hello") {
    return greeting + ", " + name + "!";
}

int square(int x) { return x * x; }
double square(double x) { return x * x; }       // overloading: same name, different parameter types

int main() {
    std::cout << greet("Ada") << " " << greet("Bob", "Hi") << "\n";
    std::cout << square(3) << " " << square(2.5) << "\n";
}
```

`greet("Ada")` uses the default and returns `Hello, Ada!`; the second call returns `Hi, Bob!`. `square(3)` has an `int` argument and selects the first version, giving 9. `square(2.5)` has a `double` argument and selects the second, giving 6.25.

## Pass by value vs by reference

By default a parameter is a new object, initialised with a copy of the argument. This is **pass by value**. The function works on its own copy, and the caller's variable cannot be affected. For an `int` the copy costs 4 bytes. For a `std::vector` of a million integers it means allocating 4 MB and copying every element, on each call.

A **reference**, written with `&` after the type, is a second name for an existing object. A reference parameter creates no new object: inside the function, the parameter name refers to the caller's variable, so nothing is copied and any change the function makes is a change to the caller's data. Adding `const` gives the combination used most often. A `const std::vector<int>&` parameter avoids the copy and promises not to modify the argument, and the compiler enforces the promise by rejecting any modifying call inside the function. A `const` reference can also bind to a temporary value, which is why `greet("Ada")` above compiles: a temporary `std::string` is built from the literal and bound to `name`.

```cpp
#include <iostream>
#include <vector>

void add_by_value(std::vector<int> v) { v.push_back(99); }        // changes a copy
void add_by_reference(std::vector<int>& v) { v.push_back(99); }   // changes the caller's vector
int sum(const std::vector<int>& v) {                               // no copy, read-only
    int total = 0;
    for (int x : v) total += x;
    return total;
}

int main() {
    std::vector<int> numbers{1, 2, 3};
    add_by_value(numbers);
    std::cout << "after by-value: " << numbers.size() << "\n";      // 3
    add_by_reference(numbers);
    std::cout << "after by-reference: " << numbers.size() << "\n";  // 4
    std::cout << "sum: " << sum(numbers) << "\n";
}
```

Trace `numbers`. It starts as `{1, 2, 3}`. `add_by_value` receives a copy, appends 99 to the copy and returns; the copy is destroyed, and the size printed is still 3. `add_by_reference` appends to the original, so the size is 4. `sum` reads `{1, 2, 3, 99}` through a `const` reference and returns 105.

**Rule of thumb:** pass small types (`int`, `double`, `char`) by value; pass large objects by `const T&`; use a plain `T&` only when the function's purpose is to modify the argument, and name the function so that the call site makes this plain.

## Lambdas

A **lambda** is a function written in place, without a name, usually to hand a small piece of behaviour to another function. `[](const std::string& a, const std::string& b) { return a.size() < b.size(); }` has three parts: the square brackets, a parameter list and a body. `std::sort` calls it to compare two elements and places `a` before `b` when it returns true. Behind the syntax, the compiler generates a small unnamed class with a call operator and creates one object of it, so a lambda costs no more than a hand-written function.

The square brackets are the **capture list**: they name the local variables from the surrounding function that the lambda may use. `[&calls]` captures `calls` by reference, so the lambda reads and writes the original variable. `[calls]` captures by value, giving the lambda its own copy made at the moment the lambda is created. Empty brackets capture nothing. Capturing by reference has one danger: if the lambda is stored and called after the surrounding function has returned, the captured variable no longer exists, and using it is undefined behaviour. Capture by value when the lambda outlives the function.

```cpp
#include <algorithm>
#include <iostream>
#include <string>
#include <vector>

int main() {
    std::vector<std::string> words{"kiwi", "fig", "banana"};
    std::sort(words.begin(), words.end(), [](const std::string& a, const std::string& b) { return a.size() < b.size(); });
    int calls = 0;
    auto counter = [&calls]() { return ++calls; };     // captures `calls` by reference
    counter(); counter();
    std::cout << words[0] << " " << words[2] << " | calls=" << counter() << "\n";
}
```

Sorting by length gives `fig`, `kiwi`, `banana`. Each call of `counter` increments the one variable `calls`, and the third call returns 3, so the program prints `fig banana | calls=3`.

## Errors you will hit first

Reference errors read strangely until you know two words. An **lvalue** is something with a name and a place in memory, such as a variable. An **rvalue** is a temporary value, such as the literal `5` or the result of `a + b`. A non-const reference must refer to something that can be modified and that will still exist afterwards, so it accepts only lvalues. The first message below comes from calling `void bump(int& n)` as `bump(5)`; pass a variable, or change the parameter to `const int&` or `int` if the function does not need to modify it.

The second message means a function was called above its declaration: move the function up, or add a declaration line such as `int square(int x);` near the top. The third is a warning that deserves to be treated as an error. The function returned a reference to one of its own local variables, whose stack frame is released on return, so the caller holds a reference to memory that is no longer valid. Return by value instead. The fourth warns that a function with a non-void return type can reach its end without a `return` statement; calling such a function is undefined behaviour.

```text
error: cannot bind non-const lvalue reference of type 'int&' to an rvalue of type 'int'
error: 'square' was not declared in this scope
warning: reference to local variable 'local' returned [-Wreturn-local-addr]
warning: no return statement in function returning non-void [-Wreturn-type]
```
