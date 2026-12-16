---
surface: formatting
tier: edit
languages: ruby
---

- [expand-method-definitions] Write Ruby method definitions with a header and closing `end` on separate lines, placing any body between them on its own lines.
- [use-consistent-ruby-hash-syntax] Use labels when all keys can be written as symbol labels and rockets for every key otherwise in a Ruby hash literal.
  prefer: { :size => 2, 'mode' => 4 }
  avoid: { size: 2, 'mode' => 4 }
- [use-ruby-word-arrays] Write a Ruby array of only unescaped, uninterpolated words as a `%w` literal.
  prefer: %w[small large]
  avoid: ['small', 'large']
- [use-ruby-symbol-arrays] Write a Ruby array of only symbols written as bare words as a `%i` literal.
  prefer: %i[small large]
  avoid: [:small, :large]
- [group-ruby-decimal-digits] Put underscores between groups of three digits counted from the right when a decimal integer literal has five or more digits.
  prefer: 120_000
  avoid: 120000
- [parenthesize-ruby-def-parameters] Wrap the parameter list in parentheses when a Ruby method takes parameters.
  prefer: def resize(width)
  avoid: def resize width
- [omit-empty-ruby-def-parentheses] Omit the empty parameter parentheses when a Ruby method declares no parameters.
  prefer: def reset
  avoid: def reset()
- [parenthesize-ruby-call-arguments] Put the arguments inside parentheses except in established command-style or DSL forms in ordinary Ruby calls that take arguments.
  prefer: box.resize(width)
  avoid: box.resize width
- [omit-empty-ruby-call-parentheses] Omit the empty call parentheses in a named Ruby call with an explicit receiver and no arguments.
  prefer: box.reset
  avoid: box.reset()
- [choose-ruby-block-delimiters] Use braces for single-line bodies and `do…end` for multiline bodies outside DSLs with an established form for Ruby blocks whose binding stays the same with either delimiter.
  prefer: items.each { |item| emit(item) }
  avoid: items.each do |item| emit(item) end
- [limit-ruby-modifier-conditionals] Reserve modifier `if` and `unless` for a single statement and condition that fit together on one line in new Ruby conditionals.
- [expand-ruby-nested-ternaries] Write the outer branch as a multiline `if…else…end` when drafting a Ruby conditional whose ternary branch would contain another ternary.
