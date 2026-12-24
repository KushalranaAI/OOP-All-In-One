### `__init__`, `__del__` and why you rarely want `__del__`

```py
class Resource:
    def __init__(self, name):
        self.name = name
        print("open", name)

    def __del__(self):                  # runs when CPython frees the object
        print("close", self.name)
```

`__del__` runs when the object is freed, and that moment depends on every reference to it. A reference left in a list, a cycle (`a.other = b; b.other = a`) or a stored exception traceback keeps the object alive longer than the code suggests. For anything that must be released at a known point, write a context manager:

```py
class Connection:
    def __enter__(self):
        print("connect")
        return self

    def __exit__(self, exc_type, exc, tb):      # runs even if the block raises
        print("disconnect")

with Connection() as conn:
    ...                                         # 'disconnect' is guaranteed after this block
```

`with` calls `__enter__` before the block and binds its return value to the name after `as`. It calls `__exit__` when the block ends. The three parameters describe the exception that ended the block, or are all `None` if there was none.

### Copies

```py
import copy
shallow = copy.copy(team)        # new outer object, same inner objects
deep = copy.deepcopy(team)       # everything duplicated
```

### Trace the example

`with Connection("A"):` first builds the object with `__init__`, then calls `__enter__`, which prints `connect A`. The body prints `  using A`. The block ends normally, so `__exit__` receives `None` three times and prints `disconnect A`.

In the second block the body raises `RuntimeError("boom")`. Python calls `__exit__` before the exception leaves the block, this time with `exc_type` set to the `RuntimeError` class, so the line printed is `disconnect B (after RuntimeError)`. The method returns `False`, which tells Python to let the exception continue, and the surrounding `except` prints the next line. Returning `True` would have swallowed the exception, which is rarely what you want.

The last part builds four names. `alias = team` is the same dictionary. `copy.copy(team)` is a new dictionary whose `"players"` entry refers to the same list. `copy.deepcopy(team)` is a new dictionary with a new list. After `team["players"].append("Grace")`, the alias and the shallow copy both show three players, and the deep copy still shows `['Ada', 'Alan']`.
