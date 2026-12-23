---
surface: formatting
tier: edit
languages: ruby
---

- [expand-method-definitions] Write a Ruby method with its header, body and `end` on separate lines instead of as a one-line method.
- [use-consistent-ruby-hash-syntax] Write every key of a Ruby hash literal as `key:` when all are plain symbols, and every key with `=>` otherwise.
  prefer: { :size => 2, 'mode' => 4 }
  avoid: { size: 2, 'mode' => 4 }
- [use-ruby-word-arrays] Write a Ruby array of plain words as a `%w` literal.
  prefer: %w[small large]
  avoid: ['small', 'large']
- [use-ruby-symbol-arrays] Write a Ruby array of plain symbols as a `%i` literal.
  prefer: %i[small large]
  avoid: [:small, :large]
- [group-ruby-decimal-digits] Put underscores between groups of three digits in a Ruby integer of five or more digits, except in ports, codes and other identifiers.
  prefer: 120_000
  avoid: 120000
- [parenthesize-ruby-call-arguments] Put the arguments of a Ruby call in parentheses, except in DSL and command-style calls such as `require`, `raise` and `puts`.
  prefer: box.resize(width)
  avoid: box.resize width
- [expand-ruby-nested-ternaries] Write a Ruby conditional with more than two outcomes as `if…elsif…else` instead of a nested ternary.
- [parenthesize-ruby-def-parameters] Wrap a Ruby method's parameter list in parentheses.
  prefer: def resize(width)
  avoid: def resize width
- [omit-empty-ruby-def-parentheses] Omit the parentheses of a Ruby method that takes no parameters.
  prefer: def reset
  avoid: def reset()
- [omit-empty-ruby-call-parentheses] Omit the empty parentheses of a Ruby call that has an explicit receiver and no arguments.
  prefer: box.reset
  avoid: box.reset()
- [choose-ruby-block-delimiters] Use braces for single-line Ruby blocks and `do…end` for multiline ones, except in DSLs with their own form.
  prefer: items.each { |item| emit(item) }
  avoid: items.each do |item| emit(item) end
- [limit-ruby-modifier-conditionals] Use modifier `if` and `unless` only for a single statement that fits on one line with its condition.
