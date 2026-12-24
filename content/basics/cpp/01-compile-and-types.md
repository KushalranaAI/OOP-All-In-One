---
title: Compiling, variables and types
order: 1
summary: The edit-compile-run cycle, main(), static types, and the built-in types you'll use every day.
---

A processor executes machine code, not text, so a C++ source file has to be translated before it can run. That translation step checks the whole program first, which is where most of your early errors will appear. This lesson covers the build cycle, the rule that every variable has one fixed type, and the fact that a C++ variable is the object itself and not a name pointing at one.

## C++ is compiled

A **compiler** is a program that translates source code into machine code, the numeric instructions a processor executes. Building `main.cpp` takes three stages. The **preprocessor** handles lines that begin with `#`: `#include <iostream>` is replaced by the full text of that library header. The compiler proper then checks the grammar and the types of the resulting text and produces an **object file** of machine code. Last, the **linker** joins your object file with the library code it uses into one **executable**, a file the operating system can run directly. One `g++` command performs all three.

The first command below builds, the second runs. `-std=c++20` selects the 2020 version of the language, `-Wall` turns on the common warnings, and `-o main` names the output file. The consequence of this design is that mistakes in grammar or types are reported before the program starts, for every line, including lines that a given run would never reach. The cost is a build step after each edit, and messages that arrive at build time instead of at the failing line.

```bash
g++ -std=c++20 -Wall main.cpp -o main    # compile (clang++ works the same)
./main                                   # run (main.exe on Windows)
```

Execution always starts in the function named `main`. Its `int` return value is the program's exit status, which the operating system receives: 0 means success, and reaching the end of `main` without a `return` also counts as returning 0. `std::cout` is the standard output stream, `<<` sends a value to it, and `std::` says the name lives in the standard library's **namespace**, a named group that keeps library names apart from yours. Every statement ends with a semicolon.

```cpp
#include <iostream>
#include <string>

int main() {
    std::string name = "Ada";
    int age = 36;
    std::cout << name << " is " << age << " years old\n";
    return 0;                              // 0 = success
}
```

## Static types

C++ is **statically typed**: every variable is declared with a **type**, and that type never changes. The type tells the compiler how many bytes to reserve and which operations are allowed. On current desktop systems an `int` takes 4 bytes and holds whole numbers from -2,147,483,648 to 2,147,483,647; a `long long` takes 8 bytes; a `double` is an 8-byte floating-point number with about 15 significant digits; a `char` is 1 byte holding one character; a `bool` is `true` or `false`. `std::string` is not built into the language: it is a class from the standard library, which is why it needs `#include <string>`.

Fixed sizes have two consequences that differ from Python and JavaScript. Arithmetic on two integers gives an integer, so `7 / 2` is 3: the fraction is discarded, not rounded. Write `7 / 2.0` to get 3.5. And an `int` can overflow: adding 1 to the largest `int` is **undefined behaviour**, meaning the language places no requirement at all on what the program does next. `auto` asks the compiler to deduce the type from the initial value; the variable is still statically typed. A local variable declared without a value, `int n;`, holds whatever bytes were in that memory, and reading it is also undefined behaviour, so give every variable an initial value.

```cpp
#include <iostream>
#include <string>

int main() {
    int count = 42;                 // whole numbers (usually 32-bit)
    long long big = 9'000'000'000;  // wider integer
    double price = 9.99;            // floating point
    bool ready = true;
    char grade = 'A';               // a single character
    std::string text = "hello";     // a class from the standard library
    auto inferred = 2.5;            // the compiler deduces double

    std::cout << count / 5 << " " << count % 5 << " " << price * 2 << " " << ready << " " << grade
              << " " << text.size() << " " << inferred << " " << big << "\n";
    std::cout << "int division: " << 7 / 2 << ", double division: " << 7 / 2.0 << "\n";
}
```

The first output line is `8 2 19.98 1 A 5 2.5 9000000000`. `42 / 5` is 8 with the fraction dropped, and `42 % 5` is the remainder, 2. A `bool` prints as 1 or 0. The apostrophes in `9'000'000'000` are digit separators that the compiler ignores; the value needs `long long` because it exceeds the `int` range. The second line prints `int division: 3, double division: 3.5`.

## Values, not names

In Python and JavaScript a variable is a name that refers to an object stored elsewhere. In C++ a variable **is** the object: declaring `std::string a` reserves the bytes of a string right there, as part of the function's own memory. Assignment and initialisation from another variable therefore **copy**. After `std::string b = a;` there are two independent strings, and changing `b` cannot affect `a`. For a `std::string` the copy duplicates every character; for an `int` it copies 4 bytes.

This is the safest default, because two variables never share state by accident, and it is the most expensive one, because copying a string of a million characters copies a million bytes. C++ gives you explicit tools to avoid a copy when you do not want one: references in lesson 3 and pointers in lesson 4. Marking a variable `const` makes it read-only after initialisation, and the compiler rejects any later assignment: `const double pi = 3.14159;`.

```cpp
#include <iostream>
#include <string>

int main() {
    std::string a = "hi";
    std::string b = a;    // a full copy
    b += "!";
    std::cout << a << " " << b << "\n";   // hi hi!
}
```

After the second line `a` and `b` both hold `hi`, in separate memory. `b += "!"` appends to `b` only, so the program prints `hi hi!`. The equivalent Python or JavaScript code with a list would have changed both names.

## Errors you will hit first

A compiler error has a fixed shape: `main.cpp:6:5: error: ...` is the file, the line, the column and the message. Start with the first error in the output and fix only that one, then rebuild. A single mistake often confuses the compiler about the lines that follow, so the later errors frequently disappear by themselves. A **warning** has the same shape with the word `warning`; the program still builds, and the warning is right often enough that you should treat each one as an error.

The first message below is from writing `cout` without `std::`. The second is a missing semicolon, and its line number is misleading: the compiler notices the problem only when it reaches the next statement, so look at the end of the line before the one reported. The third is a type mismatch, assigning the text `"42"` to an `int`; unlike JavaScript, C++ never converts text to a number on its own. The fourth is the warning for reading an uninitialised variable.

```text
error: 'cout' was not declared in this scope; did you mean 'std::cout'?
error: expected ',' or ';' before 'std'
error: invalid conversion from 'const char*' to 'int'
warning: 'n' is used uninitialized [-Wuninitialized]
```

These are the messages g++ 14 prints; clang++ words them differently and reports the same line and cause. Integer division and overflow produce no message at all: the first is defined to drop the fraction, and the second is not checked by the compiler or at run time.
