---
surface: security
tier: prompt
languages: all
---

- [writable-field-allowlist] When applying caller input to a persisted record, map only fields the caller is permitted to change.
  prefer: updateProfile(input.pick(displayName, locale))
  avoid: updateProfile(input)
- [validate-external-shape] Validate untrusted data at the entry point against the operation’s expected types and allowed values before using it.
  prefer: use parsed request matching the address schema
  avoid: use the raw request object
- [sql-bound-values] Pass input-derived SQL values as bound parameters instead of interpolating them into query text.
- [sql-structural-allowlist] When request input selects a SQL identifier or sort direction, map it to a fixed query fragment defined in application code.
  prefer: sortColumn = allowedSortColumns[requestedSort]
  avoid: sortColumn = requestedSort
- [shell-free-operands] When passing input-derived operands to a fixed executable, use a shell-free process API with separate arguments.
- [restrict-executable-operands] When an executable can interpret a user-derived operand as an option, restrict operands to its expected grammar or terminate option parsing if the executable supports it.
- [parse-size-limit] Apply a size limit to untrusted request bodies before buffering them for parsing.
- [escape-untrusted-output] When rendering untrusted text, use the encoder for the destination context.
  prefer: renderText(profileNote)
  avoid: renderRawHtml(profileNote)
- [untrusted-html] When a feature intentionally renders user-authored HTML, sanitize that markup with a maintained HTML sanitizer before rendering.
- [restrict-outbound-fetch-targets] When an untrusted URL drives a server-side request, enforce the outbound destination policy on the connected address at each hop, including redirects.
- [validate-upload-content] When uploaded files are limited to particular formats, verify their content against an allowed format instead of trusting client metadata.
  prefer: verify bytes with the PDF parser
  avoid: trust Content-Type: application/pdf
- [isolate-upload-storage] Store uploaded files outside the application's executable or directly served directories.
  prefer: store uploads behind a controlled download handler
  avoid: place uploads directly under the webroot
