---
title: Control flow
order: 2
summary: if/else, switch, for, range-based for and while loops - with braces and semicolons.
---

A program that executes each statement once, in order, cannot react to its data. **Control flow** statements decide which statements run and how many times: `if` and `switch` choose a branch, and `for` and `while` repeat a block. In C++ the compiler checks their grammar strictly, yet several common slips are legal code that does something else, so this lesson spends as much time on those as on the syntax.

## Decisions

An `if` statement evaluates the **condition** in its parentheses and runs the **block** that follows, the statements between `{` and `}`, only when the condition is true. `else if` conditions are tested in order and the first true one wins; `else` runs when none was true. The condition is converted to `bool`: for numbers, zero is false and every other value is true, and a null pointer is false. The logical operators are `&&` (and), `||` (or) and `!` (not); `&&` and `||` stop evaluating as soon as the result is known. Braces also create a **scope**: a variable declared inside a block exists only until the closing brace.

A `switch` statement compares one integer, character or enumeration value against constant `case` labels, jumps to the matching label and runs the statements below it until it meets `break`. Without `break`, execution continues into the next case, which is called **fall-through**. `default` handles every value that has no label. A `switch` cannot test a `std::string`; use `if`/`else if` for text. The **conditional operator** `condition ? a : b` is an expression that yields `a` or `b`, for places where a statement cannot go, such as the initial value of a variable.

```cpp
#include <iostream>

int main() {
    int temperature = 23;
    if (temperature > 30) {
        std::cout << "hot\n";
    } else if (temperature > 15) {
        std::cout << "pleasant\n";
    } else {
        std::cout << "cold\n";
    }
    const char* status = temperature > 0 ? "above zero" : "freezing";    // ternary
    std::cout << status << "\n";

    char command = 'q';
    switch (command) {
        case 'n': std::cout << "north\n"; break;
        case 'q': std::cout << "quit\n"; break;          // forget `break` and execution falls through
        default:  std::cout << "unknown\n";
    }
}
```

With `temperature` at 23, `23 > 30` is false and `23 > 15` is true, so the program prints `pleasant` and skips the `else`. The conditional operator selects `above zero`. In the `switch`, `'q'` skips the first label, matches the second, prints `quit`, and `break` leaves the statement.

## Loops

The classic `for (int i = 0; i < 3; ++i)` has three parts separated by semicolons. The first runs once and usually declares the counter. The second is the condition, tested before every pass, including the first. The third runs after every pass. The counter exists only inside the loop. The **range-based for**, `for (int s : scores)`, visits every element of a container in order without an index: on each pass it copies the next element into `s`. Write `for (const auto& s : scores)` to read the elements without copying them, which matters once the elements are strings or objects, and `for (auto& s : scores)` to change them in place.

A `while` loop tests its condition before each pass and suits cases where the number of passes depends on what happens inside the loop. `break` leaves the nearest enclosing loop at once, and `continue` skips to the next pass. `std::vector<int>` in the example is the standard growable array, covered in lesson 5; for now, read it as a list of `int` values.

```cpp
#include <iostream>
#include <vector>

int main() {
    for (int i = 0; i < 3; ++i) std::cout << "round " << i << "\n";

    std::vector<int> scores{72, 90, 85};
    for (int s : scores) std::cout << s << " ";          // range-based for
    std::cout << "\n";

    int n = 10;
    while (n != 1) {
        n = (n % 2 == 0) ? n / 2 : 3 * n + 1;
        if (n == 4) { std::cout << "reached 4\n"; break; }
    }
}
```

The first loop prints `round 0`, `round 1`, `round 2`; when `i` reaches 3 the condition fails and the loop ends. The second prints `72 90 85`. The `while` loop halves `n` when it is even and replaces it with `3n + 1` when it is odd:

| Pass | `n` before | Even? | `n` after | `n == 4`? |
|---|---|---|---|---|
| 1 | 10 | yes | 5 | no |
| 2 | 5 | no | 16 | no |
| 3 | 16 | yes | 8 | no |
| 4 | 8 | yes | 4 | yes: print, `break` |

The loop ends through `break` on the fourth pass, while its own condition `n != 1` was still true.

## Mistakes the compiler accepts

C++ keeps the grammar of C, in which an assignment is an expression with a value. `if (x = 5)` is therefore valid: it stores 5 in `x`, and the condition is the stored value, which is non-zero and so always true. You meant `==`. The compiler cannot call this an error, since the code is legal, but with `-Wall` it prints a warning. That is the reason to build with warnings on from the first day, and to add `-Wextra`, which enables a further group that includes the fall-through check.

Braces are optional when a branch or loop body is a single statement, as in the `for` loops above. The risk appears when you later add a second line: indentation means nothing to the compiler, so only the first statement belongs to the `if` and the second runs every time. A stray semicolon has a similar effect. `if (x > 5);` is a complete `if` with an empty body, and the block after it runs unconditionally; g++ gives no warning for it under `-Wall`. Use braces on every multi-line body.

## Errors you will hit first

An unbalanced brace is a real error, and the compiler reports it far from the cause. It keeps reading in the hope of finding the missing `}` and gives up at the end of the file, so the first message below points at the last line. Check the block you edited most recently, and let your editor's brace matching do the counting.

The second and third messages are warnings for the two accepted mistakes described above: assignment in a condition, and a `case` that runs into the next one (reported with `-Wextra`). The fourth appears when a loop compares an `int` counter with `scores.size()`. The size of a container is an unsigned type, which cannot be negative, and mixing signed and unsigned values in a comparison converts the signed one, so a negative counter would become a huge positive number. Use a range-based for, or declare the counter as `std::size_t`.

```text
error: expected '}' at end of input
warning: suggest parentheses around assignment used as truth value [-Wparentheses]
warning: this statement may fall through [-Wimplicit-fallthrough=]
warning: comparison of integer expressions of different signedness: 'int' and 'std::vector<int>::size_type' {aka 'long long unsigned int'} [-Wsign-compare]
```

The type named after `aka` in the last message depends on the platform. A loop whose condition never becomes false prints nothing and never ends. Stop it with Ctrl+C in a terminal; the Run button in this course stops a program after 10 seconds. The usual causes are a counter that is never updated and a condition such as `n != 1` on a value that steps past 1 without landing on it.
