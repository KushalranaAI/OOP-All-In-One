---
title: Pointers, memory and smart pointers
order: 4
summary: Stack vs heap, addresses and pointers, new/delete and why you should use std::unique_ptr instead.
---

A local variable disappears when its function returns, and its size must be known when the program is compiled. Many objects fit neither limit: a document that outlives the function that opened it, a list whose length depends on user input. C++ lets you create such objects in a second region of memory and makes you responsible for releasing them, which is the source of the language's most serious bugs and the reason smart pointers exist.

## Stack and heap

The **stack** is the region of memory that holds function calls. Each call pushes a frame containing that function's parameters and local variables, and returning pops the frame. Allocation is nothing more than moving one pointer, so it is as fast as memory management gets, and release is automatic and happens in a fixed order. The limits follow from the same design: an object on the stack cannot outlive the call that created it, and the whole stack is small, typically 1 to 8 MB per thread, so a very large local array can exhaust it.

The **heap**, which the C++ standard calls the free store, is memory you request explicitly while the program runs. `new Robot("R1")` finds a free block large enough, constructs a `Robot` in it and gives you the block's address. The object lives until that address is passed to `delete`, whatever function happens to be running at the time. That freedom has two costs. Allocation is slower, because the allocator must search for and track free blocks. And release is no longer automatic: something in the program must delete each object exactly once.

## Pointers

Every byte of memory has a numbered **address**. A **pointer** is a variable whose value is an address, and its type says what kind of object lives there: an `int*` holds the address of an `int`. Two operators do the work. `&score` produces the address of the variable `score`, and `*p` **dereferences** `p`: it follows the address and gives you the object stored there, to read or to write. On a 64-bit system a pointer occupies 8 bytes whatever it points at.

A pointer differs from a reference (lesson 3) in two ways. It can be changed to point at a different object, and it can point at nothing, which is written `nullptr`. Dereferencing a null pointer, or a pointer to an object that has already been destroyed (a **dangling pointer**), is undefined behaviour. In practice the operating system usually stops the program, but nothing guarantees that, and the program may instead continue with wrong data. Test a pointer that may be null before you use it.

```cpp
#include <iostream>

int main() {
    int score = 90;
    int* p = &score;               // p points at score
    std::cout << "value " << score << ", via pointer " << *p << "\n";
    *p = 95;                       // change score through the pointer
    std::cout << "score is now " << score << "\n";

    int* nothing = nullptr;        // points at nothing - check before using it
    if (!nothing) std::cout << "null pointer\n";
}
```

`p` holds the address of `score`, so `*p` reads 90 and the first line prints `value 90, via pointer 90`. `*p = 95` writes through the address into `score` itself, and the second line prints `score is now 95`. A null pointer converts to `false`, so `!nothing` is true and the third line prints.

## Owning heap memory: use smart pointers

**Ownership** means responsibility for deleting a heap object. With a raw pointer and manual `delete`, the language tracks nothing. Forget the `delete` and the memory is never returned, a **memory leak**. Delete twice, or use the pointer after deleting, and the behaviour is undefined. Even correct-looking code leaks when an exception or an early `return` skips the line that deletes. These bugs compile cleanly and often pass tests.

A **smart pointer** is a small object, itself an ordinary local variable, that holds a raw pointer and deletes the target in its **destructor**, the function that runs automatically when an object's lifetime ends. The stack's automatic clean-up then manages the heap object. `std::unique_ptr<T>` represents a single owner. It cannot be copied, because two owners would delete twice, but ownership can be handed over with `std::move`. It is the size of one raw pointer, so it costs nothing extra in memory. `std::shared_ptr<T>` allows several owners by keeping a **reference count**: each copy adds 1, each destroyed copy subtracts 1, and the object is deleted when the count reaches 0. The count costs extra memory and an update on every copy, so use `shared_ptr` only when ownership is truly shared.

```cpp
#include <iostream>
#include <memory>
#include <string>

struct Robot {
    std::string name;
    explicit Robot(std::string n) : name(std::move(n)) { std::cout << "  built " << name << "\n"; }
    ~Robot() { std::cout << "  scrapped " << name << "\n"; }
};

int main() {
    Robot* raw = new Robot("Raw-1");          // manual: YOU must delete it
    delete raw;                               // forget this -> memory leak; do it twice -> crash

    {
        auto r = std::make_unique<Robot>("Smart-2");    // owns the heap object
        std::cout << "  using " << r->name << "\n";     // -> follows the pointer
    }                                                   // freed automatically here

    auto shared = std::make_shared<Robot>("Shared-3");
    auto also = shared;                                 // two owners
    std::cout << "  owners: " << shared.use_count() << "\n";
    std::cout << "end of main\n";
}                                                       // last owner gone -> freed
```

`Robot` prints a line when it is built and when it is destroyed, so the output shows each lifetime. `Raw-1` is built and scrapped by the explicit `new` and `delete`. `Smart-2` is built, used through `r->name` (the arrow means "dereference, then access the member"), and scrapped at the closing brace of the inner block, with no `delete` in sight. `Shared-3` has two owners, so `owners: 2` is printed, and it is scrapped only after `end of main`, when both `shared` and `also` have gone out of scope.

| Tool | Meaning |
|---|---|
| plain local variable | the default: automatic lifetime, no heap |
| `std::unique_ptr<T>` | single owner of a heap object |
| `std::shared_ptr<T>` | shared ownership (reference counted) |
| `T*` / `T&` | non-owning access |

Tying the release of a resource to the lifetime of an object is called **RAII**, and it is the heart of chapter 5.

## Errors you will hit first

The compiler catches mistakes in pointer types and in ownership, and it catches nothing about lifetime. The first message below comes from `int* p = score;`: an `int` is not an address, and you meant `&score`. The second comes from using `.` on a pointer; use `->`, as the message suggests. The third is the ownership rule being enforced: `auto b = a;` tried to copy a `unique_ptr`, whose copy operation is deleted. Write `auto b = std::move(a);` to transfer ownership, after which `a` is null.

A null or dangling dereference produces no compiler message. On Linux the program typically ends with `Segmentation fault`, and on Windows with an access violation; neither says which line was responsible. Build with the options `-g -fsanitize=address` on g++ or clang++ where they are supported, and the program reports the faulty line and the line that freed the memory.

```text
error: invalid conversion from 'int' to 'int*'
error: request for member 'name' in 'p', which is of pointer type 'R*' (maybe you meant to use '->' ?)
error: use of deleted function 'std::unique_ptr<_Tp, _Dp>::unique_ptr(const std::unique_ptr<_Tp, _Dp>&) [with _Tp = int; _Dp = std::default_delete<int>]'
```

## In production

The Chromium project reports that around 70% of its high-severity security bugs are memory safety problems, and that half of those are use-after-free bugs, the dangling-pointer case described above. The C++ Core Guidelines, maintained by Bjarne Stroustrup and Herb Sutter, respond with rule R.11, "Avoid calling `new` and `delete` explicitly", and R.21, "Prefer `unique_ptr` over `shared_ptr` unless you need to share ownership". Follow both from your first program: create heap objects with `std::make_unique`, pass a plain `T&` or `T*` to code that only uses the object, and treat a `new` in your own code as something to justify.
