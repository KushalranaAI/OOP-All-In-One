---
title: Strings and exceptions
order: 5
summary: Useful string methods and formatting, then raising and handling exceptions with try/except/else/finally.
---

Almost all input reaches a program as text, and text from outside is where programs fail: a field is blank, a number has a letter in it. This lesson covers both halves of that problem: the string operations that clean text up, and **exceptions**, the mechanism Python uses to report a failure and let a caller deal with it.

## Strings

A `str` is an immutable sequence of characters. Immutable means that no operation changes a string in place: `strip`, `lower`, `replace` and every other method return a new string and leave the original as it was. That is why you write `clean = s.strip()` and not `s.strip()` on a line of its own, which computes a result and discards it. A string behaves like a read-only list of characters: `s[0]` is the first character, `len(s)` is the number of characters, and slices work as they do on lists.

Three methods do most of the work on input. `strip()` removes whitespace from both ends. `split()` cuts a string into a list of pieces at each run of whitespace, or at a separator you pass, such as `split(",")`. `"-".join(parts)` is the reverse: it glues a list of strings together with the string you call it on between them. Inside an f-string, a colon after the expression starts a **format specification**: `.2f` means 2 digits after the decimal point, `>6` means right-aligned in 6 columns, `<8` means left-aligned in 8, and `,` inserts thousands separators.

```python
s = "  Object Oriented Programming  "
clean = s.strip()
print(clean.lower(), "|", clean.split(), "|", "-".join(clean.split()))
print(clean.startswith("Object"), clean.count("o"), clean.replace("Programming", "Design"))
print(f"{3.14159:.2f} | {42:>6} | {'left':<8}| {1234567:,}")
```

`clean` is `"Object Oriented Programming"`, 27 characters with the outer spaces gone. `split()` gives `['Object', 'Oriented', 'Programming']`, and joining with `"-"` gives `Object-Oriented-Programming`. `clean.count("o")` is 1, not 3: comparison is case-sensitive, and only `Programming` contains a lower-case `o`. The last line prints `3.14 |     42 | left    | 1,234,567`. One cost to know about: building a long string with `+=` inside a loop can copy the text collected so far on every pass. Collect the pieces in a list and call `"".join(pieces)` once.

## Exceptions

An **exception** is an object that describes a failure. The statement `raise ValueError("...")` creates one and stops the current function at that line. Python then walks back through the chain of callers, looking for a `try` block that was active when the failure happened and has an `except` clause naming that exception's class or one of its parent classes. Every function on the way is abandoned where it stood. If a matching clause is found, its block runs and the program continues after the `try` statement. If none is found, Python prints a traceback and the program ends.

This design separates the place that detects a problem from the place that knows what to do about it. `parse_age` below can tell that the input is bad, but only its caller knows whether to ask again, skip the record or stop. A `try` statement has up to four parts: the `try` block holds the code that may fail, `except` handles a named failure, `else` runs only when the `try` block finished without an exception, and `finally` runs in every case, which makes it the place for clean-up such as closing a connection.

```python
def parse_age(text: str) -> int:
    age = int(text)                          # may raise ValueError
    if age < 0:
        raise ValueError(f"age can't be negative: {age}")
    return age

for raw in ["36", "-1", "abc"]:
    try:
        age = parse_age(raw)
    except ValueError as error:
        print(f"bad input {raw!r}: {error}")
    else:
        print("parsed", age)                 # runs only if no exception
    finally:
        pass                                 # always runs (clean-up)
```

Follow the three inputs. For `"36"`, `int` returns 36, the check passes, and the `else` block prints `parsed 36`. For `"-1"`, `int` returns -1, the function raises its own `ValueError`, and the `except` block prints `bad input '-1': age can't be negative: -1`. For `"abc"`, `int` itself raises before the check is reached, and the same `except` block prints `bad input 'abc': invalid literal for int() with base 10: 'abc'`. The `!r` in the f-string asks for the representation with quotes, which makes stray spaces in bad input visible.

## Your own exception classes

Exceptions are instances of classes, and those classes form a family tree. `ValueError` and `KeyError` descend from `Exception`, which descends from `BaseException`. An `except` clause catches the class it names and all of its descendants. That is the reason to define your own class: a caller can catch `InsufficientFunds` precisely and let every other failure travel on. A custom exception is often the first class a programmer writes, and it needs only one line to exist: `class InsufficientFunds(Exception): pass`.

The version below adds an initializer so that the exception carries data as well as a message. `super().__init__(...)` passes the message to the built-in `Exception`, which stores it for printing, and `self.needed` keeps the number so that the handler can use it without parsing text. Chapter 6 explains `super()` in full; for now, read it as "do what the parent class does first".

```python
class InsufficientFunds(Exception):
    def __init__(self, needed: float):
        super().__init__(f"need {needed:.2f} more")
        self.needed = needed

try:
    raise InsufficientFunds(12.5)
except InsufficientFunds as e:
    print("caught:", e, "| needed =", e.needed)
```

The handler prints `caught: need 12.50 more | needed = 12.5`. Catch the most specific class you can handle. A bare `except:` catches everything that descends from `BaseException`, including the `KeyboardInterrupt` raised when the user presses Ctrl+C, and `except Exception: pass` hides typos in your own code behind silence.

## Reading a traceback

An exception that nobody catches produces a **traceback**: the chain of calls that was in progress, oldest first, ending with the exception's class and message. Read it from the bottom. The last line says what failed. The entry directly above it is the line that raised. The entries above that show how the program got there, and the first one that belongs to a file you wrote is usually where the fix goes.

The traceback below comes from a script `ages.py` in which `load` calls `parse_age` for each row and one row is `"abc"`. The failure is on line 2, inside `parse_age`, but the bad data came in through the call on line 8. Python 3.11 and later also print a row of `^` marks under the failing expression in each entry; they are left out here.

```text
Traceback (most recent call last):
  File "ages.py", line 8, in <module>
    load(["36", "abc"])
  File "ages.py", line 6, in load
    return [parse_age(r) for r in rows]
  File "ages.py", line 2, in parse_age
    age = int(text)
ValueError: invalid literal for int() with base 10: 'abc'
```

Two other messages appear often with strings. `TypeError: 'str' object does not support item assignment` comes from `s[0] = "x"`: strings are immutable, so build a new one with `"x" + s[1:]`. `TypeError: can only concatenate str (not "int") to str` comes from `"total: " + 5`: convert with `str(5)` or use an f-string.
