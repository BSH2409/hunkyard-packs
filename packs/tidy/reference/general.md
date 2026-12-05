---
surface: formatting
tier: edit
languages: all
---

- [indent-like-file] At each nesting level, match the surrounding code's indentation characters and depth.
- [align-declaration-values] When consecutive constant or variable declarations serve one purpose and the language's formatter and style preserve manual padding, align their initial values in one column.
- [align-literal-values] When related entries in a multiline object, hash or map can keep manual padding under the language's formatter and style, align the starts of their values.
- [align-trailing-comments] When adjacent lines have trailing comments and the language's formatter and style preserve manual padding, line up the comment markers.
- [align-data-columns] When a table of test cases or data rows can keep manual padding under the language's formatter and style, align the start of each column across rows.
- [respect-line-width] Wrap code at the project's established line limit or at 100 columns if it has none, leaving indivisible tokens and literal values intact.
- [trim-trailing-whitespace] Remove trailing spaces and tabs outside whitespace-sensitive literal content.
- [single-final-newline] End source files with exactly one newline unless doing so would change a whitespace-sensitive literal or data section.
- [single-blank-line] Use at most one blank line in a row unless the language's layout calls for a wider separator.
- [keep-block-edges-tight] Keep the first and last statements next to the boundaries of a nonempty block without blank padding.
- [match-local-quotes] When writing an ordinary string literal, match the surrounding quote style unless that would add escapes or change the string.
  prefer: label('cedar', 'spruce')
  avoid: label('cedar', "spruce")
- [close-wrapped-sequences] When a collection, call or signature puts its first item below the opening delimiter, start the closing delimiter on a new line at the opening line's indentation.
