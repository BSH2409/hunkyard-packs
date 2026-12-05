---
surface: formatting
tier: edit
languages: ruby
---

- [expand-method-definitions] Write Ruby method definitions with a header and closing `end` on separate lines, placing any body between them on its own lines.
- [use-consistent-ruby-hash-syntax] In a Ruby hash literal, use labels when all keys can be written as symbol labels and rockets for every key otherwise.
  prefer: { :size => 2, 'mode' => 4 }
  avoid: { size: 2, 'mode' => 4 }
- [use-ruby-word-arrays] When a Ruby array contains only unescaped, uninterpolated words, write it as a `%w` literal.
  prefer: %w[small large]
  avoid: ['small', 'large']
- [use-ruby-symbol-arrays] When a Ruby array contains only symbols written as bare words, write it as a `%i` literal.
  prefer: %i[small large]
  avoid: [:small, :large]
- [group-ruby-decimal-digits] When a decimal integer literal has five or more digits, put underscores between groups of three digits counted from the right.
  prefer: 120_000
  avoid: 120000
- [parenthesize-ruby-def-parameters] When a Ruby method takes parameters, wrap the parameter list in parentheses.
  prefer: def resize(width)
  avoid: def resize width
- [omit-empty-ruby-def-parentheses] When a Ruby method declares no parameters, omit the empty parameter parentheses.
  prefer: def reset
  avoid: def reset()
- [parenthesize-ruby-call-arguments] In ordinary Ruby calls that take arguments, put the arguments inside parentheses except in established command-style or DSL forms.
  prefer: box.resize(width)
  avoid: box.resize width
- [omit-empty-ruby-call-parentheses] In a named Ruby call with an explicit receiver and no arguments, omit the empty call parentheses.
  prefer: box.reset
  avoid: box.reset()
- [choose-ruby-block-delimiters] For Ruby blocks whose binding stays the same with either delimiter, use braces for single-line bodies and `do…end` for multiline bodies outside DSLs with an established form.
  prefer: items.each { |item| emit(item) }
  avoid: items.each do |item| emit(item) end
- [limit-ruby-modifier-conditionals] In new Ruby conditionals, reserve modifier `if` and `unless` for a single statement and condition that fit together on one line.
- [expand-ruby-nested-ternaries] When drafting a Ruby conditional whose ternary branch would contain another ternary, write the outer branch as a multiline `if…else…end`.
