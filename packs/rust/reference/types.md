---
surface: architecture
tier: edit
languages: rust
---

- [borrow-read-only-parameters] Accept `&str` and `&[T]` instead of `String` and `Vec<T>` for parameters the function only reads.
  prefer: fn word_count(text: &str) -> usize
  avoid: fn word_count(text: String) -> usize
- [accept-into-for-owned-fields] When a constructor stores an owned string, accept `impl Into<String>` so callers can pass either borrowed or owned text.
  prefer: fn new(name: impl Into<String>) -> Self
  avoid: fn new(name: String) -> Self called with name.to_string()
- [restructure-before-cloning] Resolve a borrow conflict by restructuring ownership or borrow scopes instead of cloning only to satisfy the borrow checker.
- [wrap-ids-in-newtypes] When values of the same primitive type carry different identities, wrap each in its own newtype.
  prefer: fn ship(order: OrderId, user: UserId)
  avoid: fn ship(order: u64, user: u64)
- [parse-into-validated-types] Convert unstructured input into a type that can hold only valid values at the boundary instead of passing the raw value and rechecking it.
  prefer: let email = Email::parse(&raw)?;
  avoid: if is_valid_email(&raw) { send(&raw) }
- [model-states-as-enums] Model mutually exclusive states as an enum whose variants carry each state's data instead of a struct of flags and optional fields.
  prefer: enum Payment { Pending, Settled { at: DateTime<Utc> } }
  avoid: struct Payment { settled: bool, settled_at: Option<DateTime<Utc>> }
- [minimize-item-visibility] Keep items private by default, share crate internals with `pub(crate)`, and mark `pub` only the crate's public API.
