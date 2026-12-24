---
title: Functions
order: 3
summary: Defining functions, default and keyword arguments, *args/**kwargs, returning several values, scope, and functions as values.
---

Without functions, a calculation that is needed in five places is written five times, and a fix has to be made five times. A **function** is a named block of code that receives inputs, runs, and hands back one result. Methods, which are the behaviour of every class you will write, are functions attached to objects, so the rules in this lesson carry straight into the OOP chapters.

## Defining and calling

`def` is a statement that Python executes like any other: it creates a function object and binds the function's name to it. The body does not run at that moment. It runs each time the function is **called**, which you do by writing the name followed by parentheses. The names listed in the `def` line are **parameters**; the objects you pass in a call are **arguments**. On every call Python creates a **frame**, a record that holds the function's own names, binds each parameter to the matching argument object (the same aliasing as assignment: nothing is copied), and executes the body until it reaches `return`. The frame is then discarded and the returned object becomes the value of the call. A function that ends without `return` gives back `None`.

Arguments are matched to parameters by position, or by name when you write `greeting="Hi"`, which is a **keyword argument**. A parameter with `= value` in the `def` line has a **default** and may be left out. A function returns exactly one object, so `return min(numbers), max(numbers)` builds one tuple holding two values, and `low, high = ...` unpacks it into two names. The annotations `name: str` and `-> str` are type hints: documentation for people and tools, not checks that Python performs.

```python
def greet(name: str, greeting: str = "Hello") -> str:
    """Return a greeting. The text in triple quotes is a docstring."""
    return f"{greeting}, {name}!"

print(greet("Ada"))
print(greet("Bob", greeting="Hi"))       # keyword argument

def min_max(numbers: list[int]) -> tuple[int, int]:
    return min(numbers), max(numbers)    # returns a tuple

low, high = min_max([4, 1, 9])            # unpacking
print(low, high)
```

In `greet("Ada")`, `name` is bound to `"Ada"` and `greeting` falls back to `"Hello"`, so the call evaluates to `Hello, Ada!`. `min_max([4, 1, 9])` returns the tuple `(1, 9)`, which unpacks to `low = 1` and `high = 9`.

## Flexible arguments

A parameter written `*prices` collects every extra positional argument into a tuple, and a parameter written `**extras` collects every extra keyword argument into a dictionary. Any parameter that comes after `*prices`, such as `tax` below, can only be passed by keyword. Trace the call `total(10, 20, 5, tax=0.1, coupon="NONE")`: `prices` is `(10, 20, 5)`, `tax` is `0.1` and `extras` is `{"coupon": "NONE"}`. The sum is 35, multiplied by 1.1 and rounded to 2 decimal places, which gives `38.5`.

Default values have one behaviour that surprises nearly everyone. The default expression is evaluated once, when the `def` statement runs, and the resulting object is stored on the function. Every call that omits the argument receives that same object. With an immutable default such as `0.0` this cannot matter. With a mutable default such as `[]`, each call changes the one shared list, and the changes accumulate from call to call.

```python
def total(*prices: float, tax: float = 0.0, **extras) -> float:
    print("extras:", extras)
    return round(sum(prices) * (1 + tax), 2)

print(total(10, 20, 5, tax=0.1, coupon="NONE"))

def add_shared(item, items=[]):       # one list, created when def runs
    items.append(item)
    return items

def add_fresh(item, items=None):
    if items is None:
        items = []                    # a new list on every call
    items.append(item)
    return items

print(add_shared(1), add_shared(2))   # [1, 2] [1, 2]
print(add_fresh(1), add_fresh(2))     # [1] [2]
```

Both calls to `add_shared` return the same list object, which holds both items by the time it is printed. `add_fresh` uses `None` as the default and builds the list inside the body, where the code runs on every call. Use that pattern whenever a default should be a list, dictionary or set.

## Functions are objects

A function is an object like a number or a list. Its name can be passed as an argument, stored in a list or returned from another function, and none of that calls it: `shout` is the function, `shout("hey")` is a call. This is what lets `sorted` accept `key=len`, a function it applies to each item to decide the order, and it is the basis of the Strategy pattern in chapter 11. A `lambda` is an expression that creates a small unnamed function whose body is a single expression.

Returning a function creates a **closure**: a function that keeps access to names from the call that created it. Follow `make_counter()`. The call creates a frame with `count` bound to 0, defines `increment` inside it, and returns `increment`. The frame would normally be discarded, but `increment` still uses `count`, so Python keeps that one variable alive for as long as the function exists. The `nonlocal` line is required because, without it, the assignment `count += 1` would create a new local name inside `increment`. Each call of `make_counter()` gets its own separate `count`.

```python
def shout(text: str) -> str:
    return text.upper() + "!"

def apply(fn, value):
    return fn(value)

print(apply(shout, "hey"))
print(sorted(["kiwi", "fig", "banana"], key=len))
print(list(map(lambda x: x * x, [1, 2, 3])))

def make_counter():
    count = 0
    def increment():
        nonlocal count            # closure: remembers `count` between calls
        count += 1
        return count
    return increment

counter = make_counter()
counter(); counter()
print("counter:", counter())
```

The three calls of `counter()` return 1, 2 and 3, so the last line prints `counter: 3`. The state survives between calls without any global name, and nothing outside the closure can reach `count`. A class does the same job with more structure, which is where chapter 2 begins.

## Scope

**Scope** is the region of a program in which a name can be used. When Python meets a name inside a function, it searches four places in order: the function's own frame (local), any enclosing function (as in the closure above), the module's top level (global), and the built-in names such as `print` and `len`. The first match wins, so a local name hides a global one of the same spelling.

The rule for assignment is stricter. If a function body assigns to a name anywhere, that name is local for the entire body, and Python decides this before the function ever runs. Reading a global inside a function therefore works, while `count += 1` on a global fails, because the statement first reads a local `count` that has no value yet. The `global` statement lifts the restriction, but a function that silently changes global state is hard to test and to reuse. Pass the value in and return the new one.

## Errors you will hit first

A call is checked against the `def` line at the moment it happens, so a wrong number of arguments fails immediately and names the function. The other two errors below come from the scope rule and from a missing `return`, and both point at a line that looks innocent, so you need to know the cause to read them.

The first message is from `greet()` with no arguments. The second is from `count += 1` inside a function when `count` was assigned only at module level. The third appears one line after the real mistake: a function computed `w * h` without `return`, the caller received `None`, and the failure surfaced when the caller tried to add 1 to it. When a message mentions `NoneType`, look for a function that forgot to return.

```text
TypeError: greet() missing 1 required positional argument: 'name'
UnboundLocalError: cannot access local variable 'count' where it is not associated with a value
TypeError: unsupported operand type(s) for +: 'NoneType' and 'int'
```

Before Python 3.11 the second message read `local variable 'count' referenced before assignment`; the cause and the fix are the same.
