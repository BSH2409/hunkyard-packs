---
surface: testing
tier: edit
languages: go
paths: *_test.go, **/*_test.go
---

- [register-test-cleanup] When a Go test helper returns a resource it opened, register teardown with `t.Cleanup` so the resource outlives the helper.
- [use-synctest-clock] In modules targeting Go 1.25 or later, use `testing/synctest` for timer-driven goroutine tests that can run without external I/O.
- [keep-cleanup-context-live] When cleanup needs a live context, create one for the `t.Cleanup` callback instead of reusing `t.Context()`.
- [table-test-uniform-cases] Use table-driven subtests when cases vary by input and expected output but share the same setup and assertion logic.
- [keep-test-fatal-on-owner] When a test worker goroutine encounters a fatal failure, deliver the error to the goroutine running the test for its `t.Fatal` call.
- [mark-test-helper] When a helper reports a failure through `testing.TB`, call `t.Helper()` so the failure points to the caller.
- [subtest-assertion-owner] When using a Testify assertion object in `t.Run`, construct it with that subtest’s `*testing.T`.
  prefer: require.New(subtest)
  avoid: require.New(parent)
- [isolated-test-dir] When a Go test needs a writable scratch directory, use `t.TempDir()` for test-scoped cleanup.
  prefer: path := filepath.Join(t.TempDir(), "cache")
  avoid: path := filepath.Join(os.TempDir(), "cache")
- [run-tests-with-race] When a package starts goroutines or shares memory across them, run its tests with `-race` in CI.
