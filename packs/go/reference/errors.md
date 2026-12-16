---
surface: errors
tier: edit
languages: go
---

- [match-error-chain] Match the error chain with `errors.Is` for sentinels or `errors.As` for types when branching on a known error.
  prefer: errors.Is(err, ErrClosed)
  avoid: err == ErrClosed
- [wrap-contract-errors] Use `%w` in `fmt.Errorf` when adding context to a returned error whose cause callers are meant to inspect.
  prefer: fmt.Errorf("load record: %w", err)
  avoid: fmt.Errorf("load record: %v", err)
- [return-nil-success-error] Return literal `nil` instead of a nil pointer of a concrete error type when returning success through an `error` result.
  prefer: return result, nil
  avoid: return result, (*ReadError)(nil)
- [join-independent-errors] Use `errors.Join` when callers need to inspect multiple independent failures through one error in modules targeting Go 1.20 or later.
  prefer: return errors.Join(writeErr, closeErr)
  avoid: return writeErr
- [return-error-from-library] Return an `error` instead of panicking or terminating the process when a library operation fails in a way its caller can handle.
- [separate-status-from-value] Signal absence with a second `bool` result instead of reserving an in-band value when every value of a result type is valid.
  prefer: func lookup(key string) (int, bool)
  avoid: func lookup(key string) int
