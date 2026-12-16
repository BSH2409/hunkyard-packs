---
surface: ruby
tier: edit
languages: ruby
---

- [contain-core-extensions] Add behavior to a Ruby core type in a wrapper or a scoped refinement instead of reopening the type globally.
- [delegate-unknown-messages] Pass unrecognized messages to `super` when overriding `method_missing`.
- [mirror-dynamic-methods] Make `respond_to_missing?` recognize the same names when `method_missing` handles dynamic method names.
- [define-generated-methods] Generate a method for each known name with `define_method`, not evaluated source text, when the body can be a closure.
- [dispatch-public-messages] Use `public_send` to respect method visibility when forwarding a dynamic message through an object's public interface.
  prefer: target.public_send(action, payload)
  avoid: target.send(action, payload)
