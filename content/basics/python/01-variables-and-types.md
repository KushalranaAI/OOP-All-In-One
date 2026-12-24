---
title: Running Python, variables and types
order: 1
summary: How to run a script, what a variable really is (a name pointing at an object), and the core built-in types.
---

A program is a text file of instructions, and nothing happens until another program reads that file and carries the instructions out. This lesson covers the three facts everything later depends on: how Python runs your file, what a variable is (a name attached to an object, not a container), and how the type of an object decides what you may do with it.

## Running Python

Python is an **interpreter**: a program that reads source code and executes it directly, with no separate build step. When you run `python hello.py` (or `python3 hello.py` on macOS and Linux), the interpreter first translates the whole file into **bytecode**, a compact list of instructions for Python's internal virtual machine, and then executes those instructions from the first line to the last. Each line that does something is a **statement**. A spelling mistake in the grammar stops the translation, so nothing runs at all. Any other mistake is only found when execution reaches that line, which means lines above it have already run.

Typing `python` with no file name starts the **REPL** (read, evaluate, print loop): you type one statement, Python runs it and prints the result, then waits for the next. Use the REPL to try a single expression; use a file for anything you want to keep. The two differ in one way that surprises beginners: the REPL prints the value of every expression, while a file prints nothing unless you call `print`.

Read this program before running it and predict the second line of output.

```python
print("Hello, OOP!")
name = "Ada"
age = 36
print(f"{name} is {age} years old")     # f-strings put values inside text
```

The `=` sign is **assignment**: it attaches the name on the left to the value on the right. The `f` before the quotes makes an **f-string**, in which Python replaces each `{...}` with the value of the expression inside it. Everything after `#` on a line is a comment, which Python ignores.

## Variables are names, not boxes

An assignment such as `a = [1, 2, 3]` runs in two steps. Python evaluates the right-hand side first, which creates a list **object** (a block of memory holding a value together with its type) somewhere in memory. It then **binds** the name `a` to that object. A **variable** in Python is therefore a name that refers to an object; the name stores a **reference** (the location of the object), never the object itself. The statement `b = a` evaluates `a`, gets the same object, and binds a second name to it. No list is copied.

Two names for one object is called **aliasing**, and it has a visible consequence: a change made through one name appears through the other. Python gives you two different comparisons because of this. `a == b` asks whether the two objects hold equal values. `a is b` asks whether they are the same object, which you can also check with `id()`, a number unique to each live object. Python works this way because copying a list of a million items on every assignment would be slow; the price is that you must ask for a copy, with `list(a)` or `a.copy()`, when you want one.

```python
a = [1, 2, 3]
b = a              # b points at the SAME list
b.append(4)
print(a)           # [1, 2, 3, 4]
print(a is b)      # True - same object
print(id(a) == id(b))

c = list(a)        # an explicit copy
c.append(5)
print(a, c)
```

Trace it line by line. After line 1 there is one list and one name. After line 2 there is still one list, with two names. Line 3 appends through `b`, so `print(a)` shows `[1, 2, 3, 4]`. `list(a)` builds a second list with the same four items, so appending 5 to `c` leaves `a` unchanged and the last line prints `[1, 2, 3, 4] [1, 2, 3, 4, 5]`. This model is exactly how objects made from your own classes behave in the OOP chapters.

## Core types

Every object has a **type**, which fixes what the object can hold and which operations it supports. `type(x)` tells you the type of any object. Types divide into two groups that matter for aliasing. An **immutable** object can never change after it is created: numbers, strings, `True`, `False` and `None` are all immutable. A **mutable** object can be changed in place: lists, dictionaries and sets are mutable. When you write `age = age + 1`, Python does not alter the number 36. It creates a new object, 37, and rebinds the name `age` to it, so aliasing can never surprise you with immutable values.

Numbers come in two main kinds. An `int` is a whole number with no size limit: `10**100` is computed exactly, at the cost of being slower than the fixed-size integers of C++. A `float` is a 64-bit binary fraction with about 15 to 17 significant decimal digits, so `0.1 + 0.2` prints `0.30000000000000004`: neither 0.1 nor 0.2 can be stored exactly in binary. Division has two operators. `/` always returns a float (`7 / 2` is `3.5`), and `//` rounds down to a whole number (`7 // 2` is `3`, and `-7 // 2` is `-4`).

| Type | Examples | Mutable? |
|---|---|---|
| `int` | `42`, `-7`, `10**100` (unlimited size) | no |
| `float` | `3.14`, `1e-9` | no |
| `bool` | `True`, `False` | no |
| `str` | `"text"`, `'text'`, `"""multi-line"""` | no |
| `None` | the "no value" value | no |
| `list`, `dict`, `set` | see lesson 4 | **yes** |

```python
values = [42, 3.14, True, "hi", None, [1, 2]]
for v in values:
    print(repr(v), "is a", type(v).__name__)

print(7 / 2, 7 // 2, 7 % 2, 2 ** 10)    # true division, floor division, remainder, power
print(int("12") + 1, str(12) + "1", float("2.5"))
```

The last line shows conversion: `int("12") + 1` is the number 13, while `str(12) + "1"` is the text `"121"`, because `+` joins strings and adds numbers. Python is **dynamically typed**: the type belongs to the object, not to the name, so a name may be rebound to an object of another type. Type hints such as `age: int = 36` record your intent and are checked by separate tools such as mypy, never by Python while the program runs.

## Errors you will hit first

When a statement fails, Python stops the program and prints a **traceback**: the file name, the line number, the line itself and, last, the kind of error with a message. Read the last line first. It names the error class and says what went wrong; the lines above it say where. Three errors account for most of a beginner's first week.

A `NameError` means you used a name that has not been bound, almost always because of a typo or because the line that assigns it has not run yet. A `TypeError` means the operation does not exist for those types. A `ValueError` means the type is right and the value is not. Each of these appears below as Python 3.14 prints it; versions before 3.10 print the first one without the suggestion.

```text
NameError: name 'agee' is not defined. Did you mean: 'age'?
TypeError: can only concatenate str (not "int") to str
ValueError: invalid literal for int() with base 10: 'abc'
```

The second message comes from `"age: " + 36`. Python refuses to guess whether you meant the text `"age: 36"` or a number, so you convert explicitly: `"age: " + str(36)`, or use an f-string. The third comes from `int("abc")`. `int("3.7")` fails with the same error, because `int` accepts only text that is already a whole number; write `int(float("3.7"))` to get 3.
