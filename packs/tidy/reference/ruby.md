---
surface: formatting
tier: edit
languages: ruby
---

- [indent-with-tabs] Indent Ruby with tabs unless the repository configures or consistently uses a different indentation style.
- [align-assignments] When adjacent Ruby lines at the same indentation assign related values, align their assignment operators.
- [align-hash-rockets] Align the rockets in related multiline Ruby hash entries.
- [break-dense-hashes] When several entries in a Ruby hash contain nested literals, give each entry its own indented line.
- [break-dense-calls] When a Ruby call contains several compound arguments, give each argument its own indented line.
- [indent-ruby-arguments] When a Ruby call wraps its arguments, start them one indentation level below the call on the line after the opening parenthesis.
- [indent-ruby-parameters] When a Ruby method signature wraps, start its parameters one indentation level below the definition on the line after the opening parenthesis.
- [wrap-ruby-chains] When a Ruby chain has multiple block-taking calls, put each call's operator on a new line, including the first when it has an explicit receiver.
- [align-ruby-case-labels] In a Ruby `case` expression, align the `when` or `in` headers and any `else` with the `case` keyword.
- [indent-ruby-heredoc] When a Ruby heredoc's common indent is outside the intended string, format it as `<<~TAG` with the closing marker flush with the opening line.
- [space-ruby-hash-braces] In a nonempty single-line Ruby hash, leave one space just inside each brace.
  prefer: { size: 2 }
  avoid: {size: 2}
- [tight-ruby-array-brackets] When a Ruby array literal fits on one line, put its elements next to the brackets without padding.
  prefer: [2, 4]
  avoid: [ 2, 4 ]
