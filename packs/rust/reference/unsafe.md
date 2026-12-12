---
surface: security
tier: edit
languages: rust
---

- [state-unsafe-invariants] Precede each `unsafe` block with a `// SAFETY:` comment stating the invariants that make it sound.
  prefer: // SAFETY: `ptr` is non-null, aligned, and uniquely borrowed for this call.
  avoid: an `unsafe` block with no stated invariant
- [wrap-ffi-in-safe-api] Expose foreign function calls through a safe wrapper that checks the foreign function's preconditions.
