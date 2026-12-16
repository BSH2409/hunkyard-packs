---
surface: ruby
tier: edit
languages: ruby
---

- [keyword-options] Declare explicit keyword parameters instead of reading keys from an options hash when defining a method with named options.
- [hide-internal-methods] Make new Ruby instance methods private when they are implementation helpers with no external caller or framework hook.
- [memoize-falsey-values] Guard assignment with `defined?` instead of `||=` when a memoized result can be `false` or `nil`.
  prefer: @enabled = enabled? unless defined?(@enabled)
  avoid: @enabled ||= enabled?
- [isolate-class-state] Store class-level state each subclass needs separately in a class instance variable, not a class variable.
- [pass-no-super-arguments] Call `super()` explicitly when an override needs to call its superclass method without forwarding any arguments.
  prefer: super()
  avoid: super
- [expose-read-only-attribute] Declare `attr_reader` for an attribute that is public for reading but writable only internally.
  prefer: attr_reader :status
  avoid: attr_accessor :status
- [remove-ruby-debug-calls] Remove `debugger`, `binding.irb`, `binding.pry`, `puts`, and `pp` calls from application code before committing.
- [match-frozen-string-literal] Add the comment to each new Ruby file when the project's Ruby files declare `# frozen_string_literal: true`.
- [scope-rubocop-disables] Disable only that cop around the affected lines and state the reason when disabling a RuboCop cop inline.
  prefer: # rubocop:disable Metrics/MethodLength -- generated mapping table
  avoid: # rubocop:disable all
