---
surface: formatting
tier: edit
languages: ruby
---

- [nest-namespace-blocks] Declare Ruby namespaces with explicit nested blocks when doing so preserves the intended lexical constant lookup.
- [order-ruby-class-declarations] When Ruby class declarations can run independently, put mixins, nested types, constants, public attributes, associations and other macros before methods in that order.
- [group-inclusion-macros] In Ruby classes and modules, group `extend`, `include` and `prepend` in that order when their dependencies and method lookup permit it.
- [order-method-visibility] In Ruby classes, place protected and private instance method sections after the public instance methods in that order.
- [place-initialize-first] In a Ruby class that defines `initialize`, put it before the public instance methods.
- [place-ruby-class-methods] In a Ruby class, put the public class methods before the initializer and other instance method sections.
- [group-ruby-accessors] Within a Ruby visibility section, combine adjacent accessors of the same `attr_*` kind unless they carry separate annotations.
  prefer: attr_reader :width, :height
  avoid: attr_reader :width; attr_reader :height
- [group-ruby-requires] When Ruby requires can run independently, group standard-library, gem and local requires into separate sections in that order before the implementation.
- [place-ruby-magic-comments] When adding Ruby magic comments, put them at the top immediately after the shebang if present.
- [separate-ruby-magic-comments] When Ruby magic comments precede another header section or code, leave one blank line after the last magic comment.
- [separate-ruby-methods] Between consecutive Ruby method definitions, leave one blank line.
- [space-ruby-visibility-markers] When a standalone Ruby visibility marker separates members, leave one blank line on each side that borders a member.
