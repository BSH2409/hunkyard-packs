---
surface: testing
tier: edit
languages: rust
---

- [table-rust-test-cases] Write tests that differ only by input and expected output as one table or parameterized test instead of copied test functions.
  prefer: for (text, words) in [("a b", 2), ("", 0)] { assert_eq!(count_words(text), words, "{text:?}"); }
  avoid: fn counts_two_words(), fn counts_no_words()
- [colocate-unit-tests] Put unit tests in a `#[cfg(test)] mod tests` inside the module they test.
