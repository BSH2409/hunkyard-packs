---
surface: formatting
tier: edit
languages: ruby
---

- [nest-namespace-blocks] Declare Ruby namespaces with explicit nested blocks when doing so preserves the intended lexical constant lookup.
- [order-ruby-class-declarations] Put mixins, nested types, constants, public attributes, associations and other macros before methods in that order when Ruby class declarations can run independently.
- [group-inclusion-macros] Group `extend`, `include` and `prepend` in that order in Ruby classes and modules when their dependencies and method lookup permit it.
- [order-method-visibility] Place protected and private instance method sections after the public instance methods in that order in Ruby classes.
- [place-initialize-first] Put `initialize` before the public instance methods of a Ruby class.
- [place-ruby-class-methods] Put the public class methods before the initializer and other instance method sections in a Ruby class.
- [group-ruby-accessors] Within a Ruby visibility section, combine adjacent accessors of the same `attr_*` kind unless they carry separate annotations.
  prefer: attr_reader :width, :height
  avoid: attr_reader :width; attr_reader :height
- [group-ruby-requires] Group standard-library, gem and local requires into separate sections in that order before the implementation when Ruby requires can run independently.
- [place-ruby-magic-comments] Put Ruby magic comments at the top of the file, immediately after the shebang if there is one.
- [separate-ruby-magic-comments] Leave one blank line after the last Ruby magic comment when another header section or code follows.
- [separate-ruby-methods] Between consecutive Ruby method definitions, leave one blank line.
- [space-ruby-visibility-markers] Leave one blank line on each side of a standalone Ruby visibility marker that borders a member.
