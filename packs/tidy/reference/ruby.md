---
surface: formatting
tier: edit
languages: ruby
---

- [indent-with-tabs] Indent Ruby with tabs unless the repository configures or consistently uses a different indentation style.
- [align-assignments] Align the assignment operators of adjacent Ruby lines at the same indentation that assign related values.
- [align-hash-rockets] Align the rockets in related multiline Ruby hash entries.
- [break-dense-hashes] Give each entry of a Ruby hash its own indented line when several entries contain nested literals.
- [break-dense-calls] Give each argument of a Ruby call its own indented line when it contains several compound arguments.
- [indent-ruby-arguments] Start a wrapped Ruby call's arguments one indentation level below the call, on the line after the opening parenthesis.
- [indent-ruby-parameters] Start a wrapped Ruby method signature's parameters one indentation level below the definition, on the line after the opening parenthesis.
- [wrap-ruby-chains] Put each call's operator on a new line in a Ruby chain with multiple block-taking calls, the first included when it has an explicit receiver.
- [align-ruby-case-labels] Align the `when` or `in` headers and any `else` with the `case` keyword in a Ruby `case` expression.
- [indent-ruby-heredoc] Format a Ruby heredoc whose common indent lies outside the intended string as `<<~TAG`, with the closing marker flush with the opening line.
- [space-ruby-hash-braces] Leave one space just inside each brace of a nonempty single-line Ruby hash.
  prefer: { size: 2 }
  avoid: {size: 2}
- [tight-ruby-array-brackets] Put a single-line Ruby array literal's elements next to the brackets without padding.
  prefer: [2, 4]
  avoid: [ 2, 4 ]
