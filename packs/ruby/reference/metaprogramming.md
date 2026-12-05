---
surface: ruby
tier: edit
languages: ruby
---

- [contain-core-extensions] When adding behavior to a Ruby core type, put it in a wrapper or a scoped refinement instead of reopening the type globally.
- [delegate-unknown-messages] When overriding `method_missing`, pass unrecognized messages to `super`.
- [mirror-dynamic-methods] When `method_missing` handles dynamic method names, make `respond_to_missing?` recognize the same names.
- [define-generated-methods] When generating a method for each known name and the body can be a closure, register it with `define_method` instead of evaluating source text.
- [dispatch-public-messages] When forwarding a dynamic message through an object's public interface, use `public_send` to respect method visibility.
  prefer: target.public_send(action, payload)
  avoid: target.send(action, payload)
