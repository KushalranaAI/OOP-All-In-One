### Everything is an object

In Python every value is an object: numbers, strings, functions and classes themselves. Each one has an identity (where it lives), a type (its class) and attributes you reach with a dot. That is why you can call methods on literals:

```py
(3).bit_length()        # 2
"hello".upper()         # 'HELLO'
type(len)               # <class 'builtin_function_or_method'>
```

A class is created by the `class` statement, which runs like any other statement and produces an object of type `type`. You create an instance by calling the class as if it were a function: `Account("Ada", 100)`. Python is **dynamically typed**, meaning types belong to objects and are checked while the program runs, not before. A class does not declare its attributes in advance; they come into existence when `__init__`, the method Python runs on every new instance, assigns them.

### Trace the example

The program below does the same job twice. Follow the value of the balance.

In the procedural half, `balance` is bound to `100`. `withdraw(balance, 30)` returns `70` and the name is rebound to it. The next line rebinds `balance` to `-9999`, and Python accepts it, because a module-level name can be assigned from anywhere. The first line printed is `procedural balance: -9999`.

In the object half, `Account("Ada", 100)` creates an object and runs `__init__` with `self` set to that object, which stores `owner = "Ada"` and `_balance = 100`. `acct.withdraw(30)` tests `30 > 100`, which is false, and lowers `_balance` to `70`. `acct.withdraw(500)` tests `500 > 70`, which is true, so the method raises `ValueError("insufficient funds")` before the subtraction. The `except` block catches it and prints `refused: insufficient funds`. The balance is still `70`.

The last line reads `acct.balance`. The `@property` line above that method tells Python to run the method whenever the attribute is read, so callers get the value but have no way to assign it. The output is `Ada has 70`.
