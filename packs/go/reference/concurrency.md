---
surface: architecture
tier: edit
languages: go
---

- [pass-context-explicitly] Give operations that need cancellation a first parameter of type `context.Context` instead of storing it on a long-lived struct.
- [stop-background-goroutines] Select on the owner's cancellation signal in each blocking send, receive or wait of a long-running goroutine, so that it can exit.
- [join-owned-goroutines] Make a component's shutdown path wait for the background goroutines it owns to exit.
- [bound-goroutine-fanout] Limit concurrency with a worker pool or `errgroup.SetLimit` when the input size decides how many goroutines start.
- [close-channel-at-producer] Close a channel from its sending side, after the last sender has finished, when receivers rely on the close to stop.
- [scope-context-keys] Give a package-owned context key an unexported key type so it cannot collide with keys from other packages.
  prefer: context.WithValue(ctx, traceKey{}, id)
  avoid: context.WithValue(ctx, "trace", id)
- [pass-options-as-arguments] Pass optional business inputs to an operation as arguments or options instead of looking them up in `context.Context`.
- [narrow-channel-direction] Declare the channel direction in the parameter type of a function that only receives from or only sends to a channel.
  prefer: func consume(events <-chan Event)
  avoid: func consume(events chan Event)
- [propagate-caller-context] Pass the caller's context or a context derived from it to downstream operations in the same request.
- [defer-context-cancel] Defer the cancel function right after deriving a context, unless the context has to outlive the function.
  prefer: ctx, cancel := context.WithTimeout(ctx, 5*time.Second); defer cancel()
  avoid: ctx, _ := context.WithTimeout(ctx, 5*time.Second)
