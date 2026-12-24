---
title: Structs, headers and exceptions
order: 6
summary: Grouping data with struct, splitting code into .h/.cpp files, and throwing/catching exceptions.
---

Three things stand between the basics and object-oriented C++. Values that belong together, such as the x and y of a point, need a single type. A function that cannot do its job needs a way to say so that the caller cannot ignore. And a program of more than one file needs rules for sharing declarations. This lesson covers `struct`, exceptions and headers, in that order.

## struct: your first user-defined type

A `struct` defines a new type made of named **members**. After `struct Point { double x = 0; double y = 0; };`, `Point` can be used wherever `int` can: as a local variable, a parameter, a return type or the element type of a vector. The `= 0` after each member is a default value used when you do not supply one. `Point p{3, 4};` initialises the members in the order they are declared, and `p.x` reads or writes one of them. A `struct` is really a class whose members are public by default, which chapter 2 builds on.

A struct object is stored as its members laid side by side, so a `Point` occupies 16 bytes, two 8-byte doubles, with no hidden extras. It follows the value rules from lesson 1: assigning one `Point` to another copies both members, and passing one by value copies it. A `std::vector<Point>` holds the points themselves in one contiguous block, not pointers to them, which is a large part of why C++ handles big collections of small objects quickly.

```cpp
#include <iostream>
#include <stdexcept>
#include <string>
#include <vector>

struct Point {
    double x = 0;
    double y = 0;
};

double parse_positive(const std::string& text) {
    double value = std::stod(text);                     // throws std::invalid_argument on bad input
    if (value < 0) throw std::out_of_range("negative: " + text);
    return value;
}

int main() {
    Point p{3, 4};
    std::vector<Point> path{{0, 0}, p, {6, 8}};
    std::cout << "points: " << path.size() << ", last x = " << path.back().x << "\n";

    for (std::string raw : {"2.5", "-1", "abc"}) {
        try {
            std::cout << "parsed " << parse_positive(raw) << "\n";
        } catch (const std::out_of_range& e) {
            std::cout << "range error: " << e.what() << "\n";
        } catch (const std::invalid_argument&) {
            std::cout << "not a number: " << raw << "\n";
        }
    }
}
```

The vector receives three points: one written in place, a copy of `p`, and another written in place. The first output line is `points: 3, last x = 6`. The rest of the program is the subject of the next section.

## Exceptions

An **exception** is an object that reports a failure. `throw std::out_of_range("...")` creates one and leaves the current function immediately. The run-time system then looks for a `try` block that is in progress, first in the same function and then in each caller in turn, whose `catch` clause names the type of the thrown object or a base class of it. Every function abandoned on the way has its local variables destroyed in the normal order, a process called **stack unwinding**; this is why the smart pointers and containers of the last two lessons release their memory even when an error cuts a function short. If no handler is found anywhere, the program calls `std::terminate` and ends.

The standard exception types descend from `std::exception`, whose `what()` member returns the message. `catch` clauses are tried from top to bottom and the first match wins, so list specific types before general ones. Catch by `const` reference to avoid copying the exception object. Follow the three inputs in the program above. `"2.5"` converts to 2.5 and prints `parsed 2.5`. `"-1"` converts to -1 and fails the check, and the thrown `std::out_of_range` is caught by the first clause. `"abc"` cannot be converted, so `std::stod` itself throws `std::invalid_argument`, which the second clause catches. One detail shows in the output: since C++17 the left side of `<<` is evaluated before the right side, so the text `parsed ` has already been written when `parse_positive` throws. The second and third lines therefore read `parsed range error: negative: -1` and `parsed not a number: abc`. Call the function first and store its result in a variable if you want nothing printed on failure.

On the mainstream compilers, exceptions cost almost nothing while none is thrown and are slow when one is: a throw is far more expensive than an ordinary return. Use them for failures that should be rare, such as a missing file or malformed input, and not as a way to leave a loop. For an outcome that is expected and frequent, such as "key not found" in a lookup, return a value that can represent absence, such as `std::optional`.

## Headers and source files

The compiler processes one `.cpp` file at a time and knows nothing about the others. To compile a call to `distance(a, b)` in `main.cpp`, it needs to have seen a **declaration**, a line that states the function's name and types, even though the **definition**, the body, lives in `point.cpp`. A **header** file holds the declarations that several source files need, and each of them pulls it in with `#include "point.h"`, which pastes the header's text at that line. After every source file has been compiled, the linker connects each call to the one definition that matches it.

Two rules keep this working. A header may be included more than once into the same source file through other headers, and a `struct` must not be defined twice there, so every header starts with `#pragma once`, which makes the compiler include it a single time per source file. And each function must be defined exactly once across the whole program, so definitions go in `.cpp` files and headers contain declarations only. Headers also serve readers: `point.h` is the summary of what the module offers, without the details of how.

```c++
// point.h - the interface
#pragma once
struct Point { double x, y; };
double distance(const Point& a, const Point& b);

// point.cpp - the implementation
#include "point.h"
#include <cmath>
double distance(const Point& a, const Point& b) { return std::hypot(a.x - b.x, a.y - b.y); }

// main.cpp
#include "point.h"
```

Compile the files together with `g++ -std=c++20 main.cpp point.cpp -o app`, or use a build tool such as CMake for bigger projects. In this course each program is one file, so that you can run it in the browser.

## Errors you will hit first

The first two messages below come from the compiler. A `struct` definition must end with a semicolon after the closing brace, and forgetting it produces the first message, sometimes followed by confusing errors about the next line. The second is a typo in a member name; the compiler knows every member of `Point` and rejects any other.

The third and fourth come from the **linker**, and you can recognise them by what is missing: there is no line number in your source, and the message mentions `ld`. `undefined reference` means a function was declared and called, and no definition was found, most often because `point.cpp` was left out of the build command. `multiple definition` means the same function body was compiled into two object files, most often because the body was written in a header that two source files include. Move the body to a `.cpp` file.

```text
error: expected ';' after struct definition
error: 'struct Point' has no member named 'z'
undefined reference to `distance(Point const&, Point const&)'
multiple definition of `helper()'
```

An exception that nothing catches ends a g++-built program with the two lines below. They name the exception's type and print its `what()` text, which for `std::stod` is only the function's name. Wrap the call that can fail in `try`/`catch` at the level that can do something useful about it, such as asking the user again.

```text
terminate called after throwing an instance of 'std::invalid_argument'
  what():  stod
```

You now know enough C++ for the OOP chapters. Start with **Why OOP?**
