---
surface: testing
tier: edit
languages: go
paths: *_test.go, **/*_test.go
---

- [register-test-cleanup] Register teardown with `t.Cleanup` in a Go test helper that returns a resource it opened, so that the resource outlives the helper.
- [use-synctest-clock] Use `testing/synctest` for timer-driven goroutine tests that can run without external I/O in modules targeting Go 1.25 or later.
- [keep-cleanup-context-live] Create a fresh context inside a `t.Cleanup` callback, because `t.Context()` is already cancelled when cleanup runs.
- [table-test-uniform-cases] Use table-driven subtests when cases vary by input and expected output but share the same setup and assertion logic.
- [keep-test-fatal-on-owner] Use `t.Error` or a channel to report a failure from a goroutine in a test, and call `t.Fatal` only from the test's own goroutine.
- [subtest-assertion-owner] Construct a Testify assertion object inside `t.Run` with that subtest's `*testing.T`.
  prefer: require.New(subtest)
  avoid: require.New(parent)
- [isolated-test-dir] Use `t.TempDir()` for test-scoped cleanup when a Go test needs a writable scratch directory.
  prefer: path := filepath.Join(t.TempDir(), "cache")
  avoid: path := filepath.Join(os.TempDir(), "cache")
- [run-tests-with-race] Run `go test -race` on a changed package that starts goroutines or shares memory across them.
- [mark-test-helper] Call `t.Helper()` at the start of a test helper that reports failures, so that the failure points to the caller.
