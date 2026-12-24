---
title: Modules, files and type hints
order: 6
summary: Importing modules, organising code into files and packages, reading/writing files with `with`, and type hints.
---

A program in one 3,000-line file is hard to navigate, and a program that keeps everything in memory loses its data when it stops. This lesson covers the tools that fix both: **modules** split code across files, the `open` function and the `with` statement move data to and from disk safely, and type hints tell readers and tools what each function expects.

## Modules

Every `.py` file is a **module**, and `import` is how one file uses the names defined in another. The first time a program executes `import math`, Python searches a list of folders (the folder of the script you ran, then the standard library, then installed packages) for a module with that name, runs that file from top to bottom, and stores the resulting module object in a cache. The name `math` is then bound to the module, and you reach its contents with a dot: `math.sqrt`. Any later `import math`, anywhere in the program, finds the cached object and does not run the file again. `from collections import Counter` does the same work and binds only the name `Counter`.

Because importing a file runs it, a file that calls its main function at the top level would start doing work every time another file imported it. Python sets the variable `__name__` to `"__main__"` in the file you ran directly and to the module's own name in every imported file. Wrapping the start-up code in a test of that variable lets one file serve both as a script and as an importable module. A folder that contains an `__init__.py` file is a **package**, a module that holds other modules: `from shop.cart import Cart` loads `cart.py` from the folder `shop`.

```python
import math
from collections import Counter
from pathlib import Path

print(math.sqrt(16), math.pi)
print(Counter("mississippi").most_common(2))
print(Path("notes") / "day1.txt")
```

The first line prints `4.0 3.141592653589793`. `Counter` counts the letters and reports the two most frequent, `[('i', 4), ('s', 4)]`. `Path` overloads the `/` operator to join path parts with the right separator for the operating system, a technique covered in chapter 10. The guard described above looks like this:

```py
def main() -> None:
    ...

if __name__ == "__main__":
    main()
```

## Files and `with`

`open(path, mode)` asks the operating system for a **file handle**, a numbered resource that the system tracks for your process, and returns a file object wrapped around it. The mode decides what you may do: `"r"` reads and is the default, `"w"` writes and erases any existing content first, `"a"` appends to the end. Text you write is held in a memory buffer and reaches the disk when the buffer fills or the file is closed, so a file that is never closed can end up incomplete. Pass `encoding="utf-8"` every time: up to Python 3.14 the default encoding depends on the operating system's settings, and the same script can read a file correctly on one machine and garble it on another.

The `with` statement closes the file for you. It calls a set-up method on the file object when the block starts and a clean-up method when the block ends, and it runs the clean-up whether the block finished normally, hit `return`, or raised an exception. Writing `f = open(...)` followed by `f.close()` at the end skips the close whenever a line in between fails. Chapter 10 shows the two special methods behind `with`, which you can add to your own classes.

```python
import tempfile
from pathlib import Path

folder = Path(tempfile.mkdtemp())
path = folder / "todo.txt"
with open(path, "w", encoding="utf-8") as f:
    f.write("learn classes\nlearn inheritance\n")

with open(path, encoding="utf-8") as f:
    for number, line in enumerate(f, start=1):
        print(number, line.strip())

print(path.read_text(encoding="utf-8").splitlines())
```

The first block writes two lines; `\n` is the newline character. A file object is iterable and yields one line at a time, each still ending in its newline, which is why the loop calls `strip()`. With `enumerate(f, start=1)` the loop prints `1 learn classes` and `2 learn inheritance`. Reading line by line keeps one line in memory at a time, so it works on a file larger than your RAM, while `read_text()` loads the whole file at once and is the shorter choice for small files.

## Type hints

A **type hint** is an annotation that states the expected type of a parameter, a return value or a variable: `def find(users: dict[str, int], name: str) -> int | None`. Python stores the annotations and ignores them at run time. Calling a function annotated `n: int` with a string raises no error at the call; the function runs and fails later, or returns a wrong result. The checking is done before the program runs, by separate tools such as mypy and Pyright and by your editor, which read the hints and flag calls that do not fit.

Hints cost some typing and can be wrong, since nothing enforces them unless you run a checker. They pay for themselves on any function that someone else calls, including you in a month: the signature answers "what do I pass and what do I get back" without reading the body. `Optional[int]`, used below, means "an `int` or `None`" and is written `int | None` in Python 3.10 and later. It warns the caller that the result must be tested before use.

```python
from typing import Optional

def find(users: dict[str, int], name: str) -> Optional[int]:
    return users.get(name)

print(find({"ada": 36}, "ada"), find({}, "bob"))
```

The program prints `36 None`: the second lookup found no key, and `dict.get` returned `None` as the hint said it might.

## Errors you will hit first

Import and file errors are about names and locations, and the message quotes the name Python looked for. Compare that name, character by character, with what exists on disk. A misspelt module gives the first message below. A file that does not exist gives the second, and the usual cause is not a wrong name but a wrong starting point: a relative path such as `"data.txt"` is resolved against the **current working directory**, the folder your terminal was in when you started Python, not against the folder that holds the script.

The third message has a cause that is hard to guess. If you save your own script as `random.py`, then `import random` finds your file first, because the script's folder is searched before the standard library. Your file has no `randint`, so the call fails. Python 3.13 and later add the explanation shown, with the full path of your file; older versions print only the first half. Rename your file.

```text
ModuleNotFoundError: No module named 'maths'
FileNotFoundError: [Errno 2] No such file or directory: 'missing.txt'
AttributeError: module 'random' has no attribute 'randint' (consider renaming 'random.py' since it has the same name as the standard library module named 'random' and prevents importing that standard library module)
```

A fourth message, `ValueError: I/O operation on closed file.`, means you used a file object after its `with` block ended. Move the line inside the block, or keep the data you read in a variable and use that.

## In production

The standard library uses the `__name__` guard on its own modules. `http/server.py` defines the request-handler classes that other programs import, and the same file ends with an `if __name__ == "__main__":` block. Running `python -m http.server` executes the module as a script, and that block starts a web server for the current folder on port 8000. One file is both a library and a tool, and importing it never starts a server. Write the guard in every script from the first day, so that any function you write can later be imported and tested.

You now know enough Python for the OOP chapters. Start with **Why OOP?**
