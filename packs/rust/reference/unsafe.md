---
surface: security
tier: edit
languages: rust
---

- [state-unsafe-invariants] Precede each `unsafe` block with a `// SAFETY:` comment stating the invariants that make it sound.
  prefer: // SAFETY: `ptr` is non-null, aligned, and uniquely borrowed for this call.
  avoid: // SAFETY: this is fine.
- [wrap-ffi-in-safe-api] Wrap a foreign function in a safe function that checks its preconditions, or in an `unsafe fn` that documents those it cannot check.
