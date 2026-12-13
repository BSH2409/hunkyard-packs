---
surface: testing
tier: edit
languages: rust
---

- [colocate-unit-tests] Put unit tests in a `#[cfg(test)] mod tests` inside the module they test.
- [table-rust-test-cases] When tests differ only by input and expected output, express them as parameterized cases instead of copied test functions.
  prefer: #[rstest] #[case("hello", 5)] #[case("", 0)] fn counts_chars(#[case] input: &str, #[case] expected: usize)
  avoid: fn counts_hello(), fn counts_empty()
