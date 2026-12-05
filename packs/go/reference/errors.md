---
surface: errors
tier: edit
languages: go
---

- [match-error-chain] When branching on a known error, match the error chain with `errors.Is` for sentinels or `errors.As` for types.
  prefer: errors.Is(err, ErrClosed)
  avoid: err == ErrClosed
- [wrap-contract-errors] When adding context to a returned error whose cause callers are meant to inspect, use `%w` in `fmt.Errorf`.
  prefer: fmt.Errorf("load record: %w", err)
  avoid: fmt.Errorf("load record: %v", err)
- [return-nil-success-error] When returning success through an `error` result, return literal `nil` instead of a nil pointer of a concrete error type.
  prefer: return result, nil
  avoid: return result, (*ReadError)(nil)
- [join-independent-errors] In modules targeting Go 1.20 or later, use `errors.Join` when callers need to inspect multiple independent failures through one error.
  prefer: return errors.Join(writeErr, closeErr)
  avoid: return writeErr
- [return-error-from-library] When a library operation fails in a way its caller can handle, return an `error` instead of panicking or terminating the process.
- [separate-status-from-value] When every value of a result type is valid, signal absence with a second `bool` result instead of reserving an in-band value.
  prefer: func lookup(key string) (int, bool)
  avoid: func lookup(key string) int
