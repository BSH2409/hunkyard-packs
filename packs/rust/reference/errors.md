---
surface: errors
tier: edit
languages: rust
---

- [propagate-with-question-mark] Propagate recoverable errors with `?` instead of `unwrap()` in non-test code, and use `expect` only for invariants its message states.
  prefer: let config = read_config(path)?;
  avoid: let config = read_config(path).unwrap();
- [type-library-errors] Return a typed error enum that callers can match instead of an opaque catch-all error in a library crate.
  prefer: pub enum ParseError { MissingField(&'static str), InvalidDate(String) }
  avoid: pub fn parse(input: &str) -> anyhow::Result<Order>
- [add-context-to-app-errors] Attach context naming the failed operation when propagating an error in an application.
  prefer: .with_context(|| format!("reading config {path:?}"))?
  avoid: read_to_string(path)?
