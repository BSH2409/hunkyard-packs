---
surface: formatting
tier: edit
languages: ruby
---

- [order-ruby-class-declarations] Order the declarations of a new Ruby class as mixins, nested types, constants, attributes, associations and other macros, followed by methods.
- [order-method-visibility] Order the instance methods of a new Ruby class as public, protected and private.
- [place-ruby-class-methods] Put the public class methods of a new Ruby class before `initialize`.
- [group-ruby-accessors] Combine adjacent Ruby accessors of the same `attr_*` kind, unless they carry separate annotations.
  prefer: attr_reader :width, :height
  avoid: attr_reader :width; attr_reader :height
- [group-ruby-requires] Group the requires of a new Ruby file as standard library, gems and local files.
- [place-ruby-magic-comments] Put Ruby magic comments at the top of the file, after the shebang if there is one.
- [space-ruby-visibility-markers] Leave one blank line before and after a standalone `private` or `protected` in Ruby.
- [nest-namespace-blocks] Declare the namespaces of a new Ruby file as nested `module` and `class` blocks instead of the compact `A::B::C` form.
- [group-inclusion-macros] Order the mixin lines of a new Ruby class as `extend`, `include` and `prepend`.
- [place-initialize-first] Put `initialize` before the public instance methods of a Ruby class.
- [separate-ruby-magic-comments] Leave one blank line after the last Ruby magic comment.
- [separate-ruby-methods] Leave one blank line between Ruby method definitions.
