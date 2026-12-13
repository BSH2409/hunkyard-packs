---
surface: architecture
tier: edit
languages: cpp
---

- [own-with-smart-pointers] Own heap objects through `std::unique_ptr` created with `std::make_unique`, using `std::shared_ptr` only when ownership is shared.
  prefer: auto parser = std::make_unique<Parser>(config);
  avoid: Parser* parser = new Parser(config);
- [follow-rule-of-zero] Let members manage resources so a class needs no custom destructor, copy, or move operations, and when it needs one, define or delete all five.
- [pass-by-copy-cost] Pass cheap-to-copy types by value, large read-only types by `const&`, and sink parameters by value followed by a move.
  prefer: void rename(std::string name) { name_ = std::move(name); }
  avoid: void rename(const std::string& name) { name_ = name; } for a stored copy
- [return-optional-for-absence] Return `std::optional` for a value that may be absent instead of a sentinel or an out-parameter.
  prefer: std::optional<User> find_user(UserId id);
  avoid: bool find_user(UserId id, User* out);
- [declare-constexpr-constants] Declare compile-time constants with `constexpr` instead of macros.
  prefer: constexpr std::size_t kMaxRetries = 3;
  avoid: #define MAX_RETRIES 3
