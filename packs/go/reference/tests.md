---
surface: testing
tier: edit
languages: go
paths: *_test.go, **/*_test.go
---

- [register-test-cleanup] Register teardown with `t.Cleanup` so the resource outlives the helper when a Go test helper returns a resource it opened.
- [use-synctest-clock] Use `testing/synctest` for timer-driven goroutine tests that can run without external I/O in modules targeting Go 1.25 or later.
- [keep-cleanup-context-live] Create a fresh context for a `t.Cleanup` callback that needs a live one, instead of reusing `t.Context()`.
- [table-test-uniform-cases] Use table-driven subtests when cases vary by input and expected output but share the same setup and assertion logic.
- [keep-test-fatal-on-owner] Deliver a fatal failure from a test worker goroutine to the goroutine running the test, which makes the `t.Fatal` call.
- [mark-test-helper] Call `t.Helper()` so the failure points to the caller when a helper reports a failure through `testing.TB`.
- [subtest-assertion-owner] Construct a Testify assertion object inside `t.Run` with that subtest's `*testing.T`.
  prefer: require.New(subtest)
  avoid: require.New(parent)
- [isolated-test-dir] Use `t.TempDir()` for test-scoped cleanup when a Go test needs a writable scratch directory.
  prefer: path := filepath.Join(t.TempDir(), "cache")
  avoid: path := filepath.Join(os.TempDir(), "cache")
- [run-tests-with-race] Run a package's tests with `-race` in CI when it starts goroutines or shares memory across them.
