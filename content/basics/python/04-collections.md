---
title: Lists, tuples, dicts and sets
order: 4
summary: The four built-in collections, comprehensions, and choosing the right one.
---

One name per value stops working as soon as a program handles a hundred scores or a stock table whose size is unknown until it runs. A **collection** is one object that holds many others. Python has four built in, and they differ in two ways that decide which to use: whether the items have an order, and how fast you can find one.

## The four collections

A **list** is an ordered, mutable sequence. Internally it is an array of references, so reading `scores[0]` or `scores[-1]` (negative positions count from the end) takes the same time whatever the length, and `append` adds to the end cheaply. A **slice** such as `scores[1:3]` builds a new list from position 1 up to, but not including, position 3. A **tuple** is an ordered sequence that cannot be changed after creation. Use it for a fixed group of values that belong together, such as an (x, y) point, and unpack it into names with `x, y = point`.

A **dict** (dictionary) maps **keys** to values. It is a hash table: Python computes a number, the **hash**, from the key and uses it to jump straight to the right slot, so `stock["fig"]` takes about the same time in a dictionary of ten entries as in one of ten million. A dict remembers the order in which keys were inserted. A **set** is the same structure with keys only: it holds each value at most once and answers `"oop" in tags` in the same constant time. The price of hashing is that keys and set members must be **hashable**, which in practice means immutable: strings, numbers and tuples qualify, lists do not.

```python
# list: ordered, mutable
scores = [72, 90, 85]
scores.append(60)
scores.sort(reverse=True)
print(scores, scores[0], scores[-1], scores[1:3])

# tuple: ordered, immutable - good for fixed records
point = (3, 4)
x, y = point
print(f"x={x} y={y}")

# dict: key -> value lookup
stock = {"apple": 5, "kiwi": 0}
stock["fig"] = 12
print(stock.get("pear", 0), list(stock.keys()))
for item, qty in stock.items():
    print(f"  {item:<6}{qty:>3}")

# set: unique items, fast membership tests
tags = {"python", "oop", "python"}
print(tags, "oop" in tags, tags | {"cpp"}, tags & {"oop", "js"})
```

Trace the list. It starts as `[72, 90, 85]`, `append(60)` makes it `[72, 90, 85, 60]`, and `sort(reverse=True)` reorders that same list to `[90, 85, 72, 60]`. The first print therefore shows the list, then `90`, `60` and the slice `[85, 72]`. In the dict, `stock.get("pear", 0)` returns the fallback `0` because there is no such key, and the keys print in insertion order: `apple`, `kiwi`, `fig`. The set was written with `"python"` twice and holds it once. `|` is union and `&` is intersection, so the last value printed is `{'oop'}`. A set has no defined order, so its items may print in a different order on each run.

## Comprehensions

A **comprehension** builds a collection from an iterable in one expression. `[n * n for n in range(6)]` means: take each `n` from `range(6)`, compute `n * n`, and collect the results in a new list. It does the same work as creating an empty list and calling `append` in a `for` loop, in one line that states the result first. An optional `if` at the end keeps only the items that pass a test.

Braces with a `key: value` pair build a dict, and braces with a single expression build a set. Use a comprehension when the body is one short expression. When the logic needs several statements, or you find yourself nesting two `for` clauses with a condition, write the plain loop: it is longer and far easier to debug, because you can print inside it.

```python
squares = [n * n for n in range(6)]
evens = [n for n in squares if n % 2 == 0]
lengths = {word: len(word) for word in ["object", "class", "self"]}
print(squares, evens, lengths, sep="\n")
```

`squares` is `[0, 1, 4, 9, 16, 25]`. `evens` filters that list down to `[0, 4, 16]`. `lengths` maps each word to its length: `{'object': 6, 'class': 5, 'self': 4}`.

## Choosing

Start from the question you will ask the collection most often. If the question is "what is at position i?" or "give me everything in order", use a list. If it is "what belongs to this key?", use a dict. If it is "have I seen this before?", use a set. The difference is measurable: `x in some_list` compares `x` with the items one by one, so it takes time proportional to the length, while `x in some_set` takes about the same time at any size. For a membership test inside a loop over 100,000 items, that is the difference between a pause you notice and none.

Each choice has a cost. A dict or set uses more memory per item than a list, and it cannot hold unhashable items. A tuple cannot be changed, which is a benefit when the values must stay together and a nuisance when they should not. Inserting at the front of a list is slow, because every later item shifts one place.

| Need | Use |
|---|---|
| an ordered sequence you'll change | `list` |
| a fixed group of values | `tuple` (or a `dataclass` / `NamedTuple` with names) |
| look things up by key | `dict` |
| uniqueness / membership | `set` |

Lists, dicts and sets are **mutable**: pass one to a function and the function can change the caller's object, because the parameter is a second name for it. This aliasing is exactly what you will see in the object diagrams in the OOP chapters.

## Errors you will hit first

The two commonest errors are asking for something that is not there. A list of three items has positions 0, 1 and 2, so `scores[3]` fails with an `IndexError`. A dict lookup with square brackets on a missing key fails with a `KeyError` whose message is the key itself. Both are fixed by checking first (`if key in stock`) or, for dicts, by using `stock.get(key, default)`.

The third error comes from the hashing rule: a list used as a dict key or set member is rejected, with a message that contains `unhashable type: 'list'` (Python 3.14 prints the longer form below; older versions print only that phrase). Convert the list to a tuple. The fourth is an attempt to change a tuple.

```text
IndexError: list index out of range
KeyError: 'pear'
TypeError: cannot use 'list' as a set element (unhashable type: 'list')
TypeError: 'tuple' object does not support item assignment
```

One mistake raises no error. Methods that change a list in place, such as `sort` and `append`, return `None`, so `scores = scores.sort()` throws the list away and leaves `scores` bound to `None`. Call `scores.sort()` on its own line, or use `sorted(scores)`, which returns a new sorted list and leaves the original alone.
