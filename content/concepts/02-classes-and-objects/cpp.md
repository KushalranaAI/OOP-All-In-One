### Defining and creating

```c++
class Dog {
public:
    Dog(std::string name, int age) : name_(std::move(name)), age_(age) {}   // constructor
    std::string bark() const { return name_ + " says woof"; }
private:
    std::string name_;
    int age_;
};

Dog rex("Rex", 3);                       // on the stack: destroyed automatically at '}'
auto pip = std::make_unique<Dog>("Pip", 1);   // on the heap, owned by a smart pointer
```

### Layout and storage

The compiler knows the exact layout of a `Dog`: a `std::string` followed by an `int`, plus padding so that the next object starts at an aligned address. Methods take no space in the object. They are ordinary functions that receive the object's address as a hidden parameter.

`Dog rex(...)` reserves those bytes in the current stack frame and runs the constructor on them. There is no heap allocation and no pointer, and the object is destroyed when execution leaves the enclosing `{ }`. `std::make_unique<Dog>(...)` allocates on the heap and returns a `std::unique_ptr`, a small object that deletes the `Dog` when it goes out of scope itself. The older form, `new Dog(...)`, returns a raw pointer that you must `delete` exactly once: forgetting leaks the memory, and deleting twice is undefined behaviour. Use `make_unique`.

The part after the colon in the constructor is the **member initialiser list**. It constructs each member directly with the given value. Assigning inside the body instead would first construct `name_` as an empty string and then overwrite it.

### Trace the example

`Dog rex("Rex", 3)` builds an object in `main`'s stack frame. `pip` is a `unique_ptr` on the stack that points to a second `Dog` on the heap, so its method is called with `->`.

`Dog copy = rex;` runs the copy constructor, which the compiler generated: it copies `name_` and `age_` into a new, third object. `Dog& alias = rex;` creates no object. It is a second name for `rex`.

`copy.set_age(10)` changes only the copy. `alias.set_age(4)` changes `rex`. The second line of output is therefore `rex.age = 4, copy.age = 10`. `sizeof(Dog)` prints `40` with GCC on a 64-bit system, and `&alias == &rex` prints `true` because both names give the same address.

At the closing brace, `alias` needs nothing, `copy` and `rex` are destroyed, and the destructor of `pip` deletes the heap object. You wrote no cleanup code.
