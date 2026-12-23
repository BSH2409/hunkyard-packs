---
surface: formatting
tier: edit
languages: ruby
---

- [indent-with-tabs] Indent Ruby with tabs unless the repository configures or consistently uses a different indentation style.
- [align-assignments] Align the assignment operators of consecutive related Ruby assignments, in new files and in files that already align them.
- [align-hash-rockets] Align the rockets of a multiline Ruby hash, in new files and in files that already align them.
- [indent-ruby-parameters] Start a wrapped Ruby method signature's parameters one indentation level below the definition, on the line after the opening parenthesis.
- [break-dense-hashes] Put each entry of a Ruby hash on its own line when several entries hold nested hashes or arrays.
- [break-dense-calls] Put each argument of a Ruby call on its own line when several of them are hashes, arrays, lambdas or nested calls.
- [indent-ruby-arguments] Start a wrapped Ruby call's arguments one indentation level below the call, on the line after the opening parenthesis.
- [wrap-ruby-chains] Put each call of a Ruby chain with several blocks on its own line, starting with the dot.
- [align-ruby-case-labels] Align `when`, `in` and `else` with the `case` keyword in Ruby.
- [indent-ruby-heredoc] Write multiline Ruby text as a `<<~TAG` heredoc, with the closing tag at the indentation of the line that opens it.
- [space-ruby-hash-braces] Leave one space just inside each brace of a nonempty single-line Ruby hash.
  prefer: { size: 2 }
  avoid: {size: 2}
- [tight-ruby-array-brackets] Put a single-line Ruby array literal's elements next to the brackets without padding.
  prefer: [2, 4]
  avoid: [ 2, 4 ]
