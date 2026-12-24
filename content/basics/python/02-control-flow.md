---
title: Control flow
order: 2
summary: if/elif/else, for and while loops, range, break/continue, and match statements.
---

A program that runs every line exactly once, from top to bottom, cannot react to its data. **Control flow** is the set of statements that decide which lines run and how many times: `if` chooses one branch, `for` and `while` repeat a block, and `match` chooses a branch by the shape of a value.

## Decisions

An `if` statement evaluates its **condition**, the expression before the colon, and runs the indented lines below it only when the condition is true. Those indented lines form a **block**. Python has no braces: the indentation is the syntax, four spaces per level by convention, and the block ends at the first line that returns to the outer indentation. `elif` conditions are tested in order and the first true one wins; every later branch is skipped without being evaluated. `else` runs only when no condition was true.

The condition does not have to be `True` or `False`. Python asks any object for its **truthiness**: `False`, `None`, `0`, `0.0`, the empty string `""` and every empty container count as false ("falsy"), and everything else counts as true. That includes the string `"0"` and the list `[0]`, which are not empty. The words `and`, `or` and `not` combine conditions, and the first two **short-circuit**: they stop as soon as the answer is known and return the operand that decided it, so `0 or "default"` evaluates to `"default"`.

```python
temperature = 23
if temperature > 30:
    print("hot")
elif temperature > 15:
    print("pleasant")
else:
    print("cold")

status = "adult" if 36 >= 18 else "minor"    # conditional expression
print(status)
```

With `temperature` bound to 23, `23 > 30` is false, so Python moves to the `elif`. `23 > 15` is true, the program prints `pleasant`, and the `else` branch is never looked at. The last statement is a **conditional expression**: it produces a value, here `"adult"`, where an `if` statement would only run code.

## Loops

A `for` loop runs its block once for each item of an **iterable**, which is any object that can hand out its items one at a time: a list, a string, a range, the keys of a dictionary, the lines of a file. Python does not count an index for you. It asks the iterable for an **iterator** (a small object that remembers the current position), then repeatedly asks the iterator for the next item, binds the loop variable to it and runs the block, until the iterator reports that nothing is left. `range(3)` produces 0, 1, 2 on demand without building a list, and `range(2, 10, 3)` produces 2, 5, 8: start, stop (excluded) and step.

A `while` loop re-evaluates its condition before every pass and stops when it is false. Use `for` when you know what you are iterating over, and `while` when the number of passes depends on something computed inside the loop. Two statements change the flow inside either loop: `break` leaves the nearest enclosing loop at once, and `continue` skips the rest of the block and starts the next pass. A `while` whose condition never becomes false runs forever; press Ctrl+C in a terminal to stop it. The Run button in this course stops a program after 10 seconds.

```python
for i in range(3):                    # 0, 1, 2
    print("round", i)

for index, fruit in enumerate(["apple", "kiwi"]):
    print(index, fruit)

for name, score in zip(["ada", "bob"], [90, 72]):
    print(f"{name}: {score}")

n = 10
while n > 1:
    n = n // 2 if n % 2 == 0 else 3 * n + 1
    if n == 4:
        print("reached 4, stopping")
        break
```

`enumerate` pairs each item with its position, and `zip` pairs the items of two iterables and stops at the shorter one. The `while` loop halves `n` when it is even and replaces it with `3n + 1` when it is odd. Trace the values:

| Pass | `n` before | Even? | `n` after | `n == 4`? |
|---|---|---|---|---|
| 1 | 10 | yes | 5 | no |
| 2 | 5 | no | 16 | no |
| 3 | 16 | yes | 8 | no |
| 4 | 8 | yes | 4 | yes: print, `break` |

The loop ends through `break` on the fourth pass, not through its condition, which was still true.

## Pattern matching (Python 3.10+)

A `match` statement compares one value against a list of **patterns**, top to bottom, and runs the block of the first pattern that fits. A pattern describes a shape. `["go", direction]` fits a sequence of exactly two items whose first item equals `"go"`, and it binds the second item to the name `direction`. `["take", *items]` fits a sequence that starts with `"take"` and collects the rest, zero or more items, into the list `items`. The pattern `_` fits anything and binds nothing, so it goes last as the default.

Unlike a chain of `if` tests, a pattern checks the length, checks the fixed parts and extracts the variable parts in one step. For comparing a value against two or three constants, `if`/`elif` is as clear and works on every Python version, so use `match` when you need to take a value apart. One rule catches people: a bare name in a pattern captures, it does not compare. `case north:` fits any value at all and binds it to `north`.

```python
def describe(command: str) -> str:
    match command.split():
        case ["go", direction]:
            return f"moving {direction}"
        case ["take", *items]:
            return f"taking {', '.join(items)}"
        case ["quit"]:
            return "bye"
        case _:
            return "unknown command"

for c in ["go north", "take key lamp", "dance"]:
    print(describe(c))
```

`"go north".split()` is `["go", "north"]`, which fits the first pattern with `direction` bound to `"north"`. `"take key lamp"` fits the second with `items` bound to `["key", "lamp"]`. `"dance"` becomes a one-item list that fits neither of the first three patterns, so the default answers `unknown command`. `"go north west"` would also reach the default, because the first pattern demands exactly two items.

## Errors you will hit first

Most first errors in control flow are **syntax errors**: the text does not follow Python's grammar, so the file cannot be translated and no line of it runs. That is why a program with a syntax error on line 40 prints nothing from lines 1 to 39. The message shows the offending line with a `^` marker under the place where Python gave up, which is at or shortly after the real mistake.

The first message below comes from an `if` whose body is not indented. The second comes from writing `if x = 5:`; a single `=` binds a name, and a comparison needs `==`. The third is a missing colon at the end of an `if`, `for` or `while` line. The fourth is not a syntax error: it appears at run time from `for i in 3:`, because a number cannot hand out items. Write `range(3)`.

```text
IndentationError: expected an indented block after 'if' statement on line 1
SyntaxError: invalid syntax. Maybe you meant '==' or ':=' instead of '='?
SyntaxError: expected ':'
TypeError: 'int' object is not iterable
```

A fifth mistake prints no message at all: a line indented one level too far or too little still runs, but in the wrong block. When a loop runs a line once that should run every pass, check the indentation of that line first.
