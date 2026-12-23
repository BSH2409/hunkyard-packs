---
surface: architecture
tier: edit
languages: cpp
---

- [follow-rule-of-zero] Let members manage resources so that a class needs no destructor, copy or move operations, and define or delete all five when it needs any of them.
- [return-optional-for-absence] Return `std::optional` from a new function whose value may be absent instead of a sentinel or an out-parameter, in C++17 or later.
  prefer: std::optional<User> find_user(UserId id);
  avoid: bool find_user(UserId id, User* out);
- [own-with-smart-pointers] Own heap objects through `std::unique_ptr` created with `std::make_unique`, and use `std::shared_ptr` only for shared ownership, unless a framework parent owns the object.
  prefer: auto parser = std::make_unique<Parser>(config);
  avoid: Parser* parser = new Parser(config);
- [pass-by-copy-cost] Pass cheap-to-copy types by value, large read-only types by `const&`, and sink parameters by value followed by a move.
  prefer: void rename(std::string name) { name_ = std::move(name); }
  avoid: void rename(const std::string& name) { name_ = name; } for a stored copy
- [declare-constexpr-constants] Declare compile-time constants with `constexpr` instead of macros.
  prefer: constexpr std::size_t kMaxRetries = 3;
  avoid: #define MAX_RETRIES 3
