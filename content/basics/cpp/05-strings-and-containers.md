---
title: Strings and standard containers
order: 5
summary: std::string, std::vector, std::map, std::unordered_map, std::set and the algorithms that work on them.
---

Lesson 4 showed that heap memory must be released exactly once, and that doing it by hand goes wrong. A program still needs text of any length and collections that grow. The standard library's **containers** solve this: each one is a class that allocates heap memory for its elements, grows as needed and releases everything in its destructor, so you get dynamic data without writing `new` or `delete`.

## std::string

A `std::string` owns a block of characters and knows its length. `s += " Programming"` appends in place, and if the current block is too small the string allocates a larger one, copies the characters across and frees the old block. You never see this; you see a value that behaves like an `int`: it can be copied, compared with `==`, passed to functions and returned from them. `size()` returns the number of `char` elements, which equals the number of characters for English text and is larger for text in an encoding such as UTF-8 where one character can take several bytes.

Positions count from 0. `find` searches for a substring and returns the position of the first match; when there is no match it returns the special value `std::string::npos`, which you must test for before using the result as a position. `substr(start, count)` returns a new string holding `count` characters starting at `start`. Individual characters are read with `s[i]`, which does not check that `i` is in range, or `s.at(i)`, which does.

```cpp
#include <iostream>
#include <string>

int main() {
    std::string s = "Object Oriented";
    s += " Programming";
    std::cout << s << " | length " << s.size() << " | find: " << s.find("Oriented")
              << " | substr: " << s.substr(0, 6) << "\n";
}
```

After the append, `s` is `Object Oriented Programming`, 27 characters. `Oriented` starts at position 7, because `Object` and the space occupy positions 0 to 6, and `substr(0, 6)` is `Object`. The program prints `Object Oriented Programming | length 27 | find: 7 | substr: Object`.

## std::vector and algorithms

`std::vector<T>` is a growable array: its elements, all of type `T`, sit side by side in one heap block, so `scores[2]` is a single address calculation and takes the same time at any size. A vector tracks two numbers, its **size** (elements in use) and its **capacity** (elements the current block can hold). `push_back` writes into spare capacity when there is some. When there is none, the vector allocates a larger block, moves every element into it and frees the old one. Appending is therefore cheap on average, and it has a consequence: any pointer or reference to an element becomes invalid when the vector grows.

The standard **algorithms**, from the headers `<algorithm>` and `<numeric>`, do not take a container. They take a pair of **iterators**, objects that mark positions in a sequence: `begin()` marks the first element and `end()` marks the position one past the last. `std::sort(scores.begin(), scores.end())` sorts everything between the two. This indirection lets one `sort` work on any container that provides suitable iterators, and lets you sort part of a vector by passing different positions. `std::accumulate` adds the elements to a starting value, and `std::count_if` counts those for which a lambda returns true.

```cpp
#include <algorithm>
#include <iostream>
#include <numeric>
#include <vector>

int main() {
    std::vector<int> scores{72, 90, 85};            // a growable array
    scores.push_back(60);
    std::sort(scores.begin(), scores.end());
    int total = std::accumulate(scores.begin(), scores.end(), 0);
    std::cout << "min " << scores.front() << " max " << scores.back() << " total " << total << "\n";

    auto big = std::count_if(scores.begin(), scores.end(), [](int x) { return x > 80; });
    std::cout << big << " scores above 80\n";
}
```

The vector starts as `{72, 90, 85}`, becomes `{72, 90, 85, 60}` after `push_back`, and `{60, 72, 85, 90}` after the sort. `front()` is 60, `back()` is 90, and the total is 307, so the first line prints `min 60 max 90 total 307`. Two elements, 85 and 90, exceed 80, and the second line prints `2 scores above 80`.

## Maps and sets

A **map** stores key-value pairs and finds a value by its key. The library offers two, built on different data structures. `std::map<K, V>` keeps its entries in a balanced search tree ordered by key: a lookup takes about log2(n) comparisons, 20 for a million entries, and iterating visits the keys in sorted order. `std::unordered_map<K, V>` is a hash table: it computes a number from the key and jumps to the matching slot, so a lookup takes roughly constant time on average, and iteration order is unspecified. Use `unordered_map` by default for lookups, and `map` when you need the keys in order.

The subscript operator on a map has a side effect that catches everyone once. `stock["fig"]` returns the value for `"fig"`, and if the key is absent it first inserts the key with a default value (0 for `int`). Reading a missing key with `[]` therefore adds an entry and returns 0 with no error. Use `count(key)` or, since C++20, `contains(key)` to test for presence, and `at(key)`, which throws `std::out_of_range`, when a missing key is a bug. `std::set<T>` holds unique values in sorted order and ignores an insertion of a value it already has. The loop below uses a **structured binding**, `const auto& [item, qty]`, to give names to the two halves of each pair.

```cpp
#include <iostream>
#include <map>
#include <set>
#include <string>
#include <unordered_map>

int main() {
    std::map<std::string, int> stock{{"kiwi", 0}, {"apple", 5}};     // sorted by key
    stock["fig"] = 12;
    for (const auto& [item, qty] : stock) std::cout << "  " << item << ": " << qty << "\n";   // structured bindings

    std::unordered_map<std::string, int> ages{{"ada", 36}};          // hash table, unordered
    std::cout << "has bob? " << ages.count("bob") << " | ada=" << ages.at("ada") << "\n";

    std::set<std::string> tags{"cpp", "oop", "cpp"};                 // unique, sorted
    std::cout << "tags: " << tags.size() << "\n";
}
```

The map was filled in the order kiwi, apple, fig and prints in key order: `apple: 5`, `fig: 12`, `kiwi: 0`. `ages.count("bob")` is 0 and `ages.at("ada")` is 36. The set received `cpp` twice and holds 2 elements.

| Container | Like… | Lookup |
|---|---|---|
| `std::vector<T>` | Python list / JS array | by index, O(1) |
| `std::map<K,V>` | sorted dict | O(log n) |
| `std::unordered_map<K,V>` | dict / JS Map | O(1) average |
| `std::set<T>` | sorted set | O(log n) |
| `std::array<T,N>` | fixed-size array | by index |

Containers **own** their elements. Copying a container copies every element, and destroying it destroys them, which is why lesson 3 told you to pass containers by `const` reference. Start with `std::vector` for any sequence: processors read contiguous memory quickly, so a vector is usually the fastest choice at small and medium sizes, even for jobs where another container looks better on paper.

## Errors you will hit first

The most dangerous mistake prints nothing. `scores[5]` on a vector of 3 elements is not checked: it reads whatever memory lies past the block, which is undefined behaviour, and the program may print a random number and carry on. `scores.at(5)` performs the check and throws `std::out_of_range`. If nothing catches the exception, a program built with g++ ends with the first two lines below, which state the index and the size. Use `at` while you are learning, and prefer range-based loops, which cannot run past the end.

The third message appears when you write `std::cout << scores`. The stream knows how to print numbers and strings, not containers, so loop over the elements and print each one. The fourth comes from using `[]` on a map received as a `const` reference: because `[]` may insert, it is not allowed on a constant map. Use `at` or `find` there. Both messages are long because the compiler lists the full type names; the part to read is up to the first parenthesis or type name.

```text
terminate called after throwing an instance of 'std::out_of_range'
  what():  vector::_M_range_check: __n (which is 5) >= this->size() (which is 3)
error: no match for 'operator<<' (operand types are 'std::ostream' {aka 'std::basic_ostream<char>'} and 'std::vector<int>')
error: passing 'const std::map<std::__cxx11::basic_string<char>, int>' as 'this' argument discards qualifiers
```
