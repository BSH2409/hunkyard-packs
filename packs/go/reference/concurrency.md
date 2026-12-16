---
surface: architecture
tier: edit
languages: go
---

- [propagate-caller-context] Pass the caller’s context or a context derived from it to downstream operations in the same request.
- [pass-context-explicitly] Give operations that need cancellation a first parameter of type `context.Context` instead of storing it on a long-lived struct.
- [stop-background-goroutines] Make a goroutine's blocking operation respond to its owner's cancellation signal when the goroutine can block indefinitely.
- [join-owned-goroutines] Make a component's shutdown path wait for the background goroutines it owns to exit.
- [bound-goroutine-fanout] Bound concurrent work with a worker pool or the existing group’s concurrency limit when input size controls how many goroutines can start.
- [close-channel-at-producer] Close a completion-signalling data channel on the sending side, after the final sender exits.
- [scope-context-keys] Give a package-owned context key an unexported key type so it cannot collide with keys from other packages.
  prefer: context.WithValue(ctx, traceKey{}, id)
  avoid: context.WithValue(ctx, "trace", id)
- [pass-options-as-arguments] Pass optional business inputs to an operation as arguments or options instead of looking them up in `context.Context`.
- [narrow-channel-direction] Declare the matching channel direction in the parameter type of a function that only receives from or only sends to a channel.
  prefer: func consume(events <-chan Event)
  avoid: func consume(events chan Event)
- [defer-context-cancel] Defer the cancel function in the same scope when deriving a context with a timeout, deadline, or cancel function.
  prefer: ctx, cancel := context.WithTimeout(ctx, 5*time.Second); defer cancel()
  avoid: ctx, _ := context.WithTimeout(ctx, 5*time.Second)
