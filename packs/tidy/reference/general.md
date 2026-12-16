---
surface: formatting
tier: edit
languages: all
---

- [indent-like-file] At each nesting level, match the surrounding code's indentation characters and depth.
- [align-declaration-values] Align the initial values of consecutive constant or variable declarations that serve one purpose in one column when the language's formatter and style preserve manual padding.
- [align-literal-values] Align the starts of the values of related entries in a multiline object, hash, or map when the language's formatter and style keep manual padding.
- [align-trailing-comments] Line up the comment markers when adjacent lines have trailing comments and the language's formatter and style preserve manual padding.
- [align-data-columns] Align the start of each column across rows when a table of test cases or data rows can keep manual padding under the language's formatter and style.
- [respect-line-width] Wrap code at the project's established line limit or at 100 columns if it has none, leaving indivisible tokens and literal values intact.
- [trim-trailing-whitespace] Remove trailing spaces and tabs outside whitespace-sensitive literal content.
- [single-final-newline] End source files with exactly one newline unless doing so would change a whitespace-sensitive literal or data section.
- [single-blank-line] Use at most one blank line in a row unless the language's layout calls for a wider separator.
- [keep-block-edges-tight] Keep the first and last statements next to the boundaries of a nonempty block without blank padding.
- [match-local-quotes] Match the surrounding quote style unless that would add escapes or change the string when writing an ordinary string literal.
  prefer: label('cedar', 'spruce')
  avoid: label('cedar', "spruce")
- [close-wrapped-sequences] Start the closing delimiter on a new line at the opening line's indentation when a collection, call, or signature puts its first item below the opening delimiter.
