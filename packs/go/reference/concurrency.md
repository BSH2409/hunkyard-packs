---
surface: architecture
tier: edit
languages: go
---

- [propagate-caller-context] Pass the caller’s context or a context derived from it to downstream operations in the same request.
- [pass-context-explicitly] Give operations that need cancellation a first parameter of type `context.Context` instead of storing it on a long-lived struct.
- [stop-background-goroutines] For a goroutine that can block indefinitely, make the blocking operation respond to its owner’s cancellation signal.
- [join-owned-goroutines] When a component owns background goroutines, have its shutdown path wait for them to exit.
- [bound-goroutine-fanout] When input size controls how many goroutines can start, bound concurrent work with a worker pool or the existing group’s concurrency limit.
- [close-channel-at-producer] When a data channel signals completion by closing, make the sending side close it after the final sender exits.
- [scope-context-keys] When defining a package-owned context key, give it an unexported key type to prevent collisions with keys in other packages.
  prefer: context.WithValue(ctx, traceKey{}, id)
  avoid: context.WithValue(ctx, "trace", id)
- [pass-options-as-arguments] When an operation accepts optional business inputs, pass them as arguments or options instead of looking them up in `context.Context`.
- [narrow-channel-direction] When a function only receives from or only sends to a channel, declare the matching channel direction in its parameter type.
  prefer: func consume(events <-chan Event)
  avoid: func consume(events chan Event)
- [defer-context-cancel] When deriving a context with a timeout, deadline, or cancel function, defer the cancel function in the same scope.
  prefer: ctx, cancel := context.WithTimeout(ctx, 5*time.Second); defer cancel()
  avoid: ctx, _ := context.WithTimeout(ctx, 5*time.Second)
