---
surface: ruby
tier: edit
languages: ruby
---

- [keyword-options] When defining a method with named options, declare explicit keyword parameters instead of reading keys from an options hash.
- [hide-internal-methods] Make new Ruby instance methods private when they are implementation helpers with no external caller or framework hook.
- [memoize-falsey-values] When a memoized result can be `false` or `nil`, guard assignment with `defined?` instead of `||=`.
  prefer: @enabled = enabled? unless defined?(@enabled)
  avoid: @enabled ||= enabled?
- [isolate-class-state] When each subclass needs its own class-level state, store it in a class instance variable instead of a class variable.
- [pass-no-super-arguments] When an override needs to call its superclass method without forwarding any arguments, call `super()` explicitly.
  prefer: super()
  avoid: super
- [expose-read-only-attribute] When an attribute is public for reading but writable only internally, declare `attr_reader` for it.
  prefer: attr_reader :status
  avoid: attr_accessor :status
