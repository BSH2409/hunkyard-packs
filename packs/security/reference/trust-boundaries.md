---
surface: security
tier: prompt
languages: all
---

- [writable-field-allowlist] Map only fields the caller is permitted to change when applying caller input to a persisted record.
  prefer: updateProfile(input.pick(displayName, locale))
  avoid: updateProfile(input)
- [validate-external-shape] Validate untrusted data at the entry point against the operation’s expected types and allowed values before using it.
  prefer: use parsed request matching the address schema
  avoid: use the raw request object
- [sql-bound-values] Pass input-derived SQL values as bound parameters instead of interpolating them into query text.
- [sql-structural-allowlist] Map request input that selects a SQL identifier or sort direction to a fixed query fragment defined in application code.
  prefer: sortColumn = allowedSortColumns[requestedSort]
  avoid: sortColumn = requestedSort
- [shell-free-operands] Use a shell-free process API with separate arguments when passing input-derived operands to a fixed executable.
- [restrict-executable-operands] Restrict a user-derived operand to the executable's expected grammar, or terminate option parsing if it supports that, when the executable can read the operand as an option.
- [parse-size-limit] Apply a size limit to untrusted request bodies before buffering them for parsing.
- [escape-untrusted-output] Use the encoder for the destination context when rendering untrusted text.
  prefer: renderText(profileNote)
  avoid: renderRawHtml(profileNote)
- [untrusted-html] Sanitize user-authored HTML that a feature intentionally renders with a maintained HTML sanitizer before rendering it.
- [restrict-outbound-fetch-targets] Enforce the outbound destination policy on the connected address at each hop, redirects included, when an untrusted URL drives a server-side request.
- [validate-upload-content] Verify uploaded files' content against the allowed formats instead of trusting client metadata when uploads are limited to particular formats.
  prefer: verify bytes with the PDF parser
  avoid: trust Content-Type: application/pdf
- [isolate-upload-storage] Store uploaded files outside the application's executable or directly served directories.
  prefer: store uploads behind a controlled download handler
  avoid: place uploads directly under the webroot
