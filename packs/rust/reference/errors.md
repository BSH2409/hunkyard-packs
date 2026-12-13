---
surface: errors
tier: edit
languages: rust
---

- [propagate-with-question-mark] In non-test code, propagate recoverable errors with `?` instead of `unwrap()`, and use `expect` only for invariants its message states.
  prefer: let config = read_config(path)?;
  avoid: let config = read_config(path).unwrap();
- [type-library-errors] In a library crate, return a typed error enum that callers can match instead of an opaque catch-all error.
  prefer: pub enum ParseError { MissingField(&'static str), InvalidDate(String) }
  avoid: pub fn parse(input: &str) -> anyhow::Result<Order>
- [add-context-to-app-errors] In an application, attach context naming the failed operation when propagating an error.
  prefer: .with_context(|| format!("reading config {path:?}"))?
  avoid: read_to_string(path)?
