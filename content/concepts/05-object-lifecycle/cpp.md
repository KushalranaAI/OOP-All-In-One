### Constructors, destructors and RAII

```c++
class File {
public:
    explicit File(const std::string& path) : f_(std::fopen(path.c_str(), "w")) {
        if (!f_) throw std::runtime_error("cannot open " + path);
    }
    ~File() { if (f_) std::fclose(f_); }       // runs at the end of scope, also on exceptions
    File(const File&) = delete;                // a file handle cannot be copied
    File& operator=(const File&) = delete;
    File(File&& other) noexcept : f_(std::exchange(other.f_, nullptr)) {}   // but it can be moved
private:
    std::FILE* f_;
};
```

This class owns one raw resource, so it has to say what copying means. Copying is deleted, because two objects closing the same handle would be an error. The **move constructor**, the one taking `File&&`, takes the handle from the source and leaves `nullptr` behind, so exactly one object closes it.

### Smart pointers instead of `new` and `delete`

Most classes should own no raw resource. Give them members that manage themselves (`std::string`, `std::vector`, smart pointers) and the compiler-generated copy, move and destructor are correct. That is the rule of zero.

| | ownership | freed when |
|---|---|---|
| `std::unique_ptr<T>` | exactly one owner (movable, not copyable) | the owner goes out of scope |
| `std::shared_ptr<T>` | shared, reference-counted | the last owner goes away |
| `T*` / `T&` (raw) | none: a non-owning view | never by you |

### Trace the example

The inner braces in `main` form a scope. `Connection a("A")` prints `connect A`, the next line prints `  using A`, and at the closing brace the destructor prints `disconnect A`.

In the `try` block, `Connection b("B")` prints `connect B` and then an exception is thrown. Before control reaches the `catch` block, C++ destroys every local object of the block being left. So `disconnect B` appears before `  error handled`, which is why the message says "already".

`std::make_unique<Connection>("C")` prints `connect C` and returns the owner. `std::move(owner)` transfers the pointer to `new_owner` and leaves `owner` holding `nullptr`, so the comparison prints `true`. Writing `auto second = owner;` instead would not compile: g++ reports `use of deleted function` for the `unique_ptr` copy constructor.

`Team copy = reds;` uses the generated copy constructor, and `std::vector` copies its elements, so the two teams have separate lists: after the `push_back`, the copy has 2 players and the original has 3. At the end of `main` the locals are destroyed in reverse order of creation, and the destructor of `new_owner` deletes the connection, printing `disconnect C` last.
