---
surface: ruby
tier: edit
languages: ruby
---

- [keyword-options] Declare the named options of a new method as keyword parameters instead of reading them from an options hash.
- [hide-internal-methods] Make new Ruby instance methods private when they are implementation helpers with no external caller or framework hook.
- [memoize-falsey-values] Check `defined?` instead of using `||=` when a memoized result can be `false` or `nil`.
  prefer: return @bulk if defined?(@bulk); @bulk = client.bulk_supported?
  avoid: @bulk ||= client.bulk_supported?
- [isolate-class-state] Store class-level state each subclass needs separately in a class instance variable, not a class variable.
- [pass-no-super-arguments] Call `super()` with empty parentheses when the parent method takes no arguments.
  prefer: super()
  avoid: super
- [expose-read-only-attribute] Declare `attr_reader` for an attribute that is public for reading but writable only internally.
  prefer: attr_reader :status
  avoid: attr_accessor :status
- [remove-ruby-debug-calls] Remove the `debugger`, `binding.irb`, `binding.pry` and debugging `puts` or `pp` calls you added before handing off.
- [match-frozen-string-literal] Start each new Ruby file with `# frozen_string_literal: true` when the project's other files do.
- [scope-rubocop-disables] Name the cop and the reason in an inline RuboCop disable, around only the affected lines.
  prefer: # rubocop:disable Metrics/MethodLength -- generated mapping table
  avoid: # rubocop:disable all
