---
surface: security
tier: prompt
languages: all
---

- [writable-field-allowlist] Copy only the fields a caller may change from request input to a stored record.
  prefer: updateProfile(input.pick(displayName, locale))
  avoid: updateProfile(input)
- [validate-external-shape] Validate untrusted data at the entry point against the operation's expected types and allowed values before using it.
  prefer: const address = addressSchema.parse(req.body)
  avoid: const address = req.body
- [sql-bound-values] Pass input-derived SQL values as bound parameters instead of interpolating them into query text.
- [sql-structural-allowlist] Map a requested sort column or direction to a fixed SQL fragment defined in application code.
  prefer: sortColumn = allowedSortColumns[requestedSort]
  avoid: sortColumn = requestedSort
- [shell-free-operands] Run a program with input-derived arguments through an API that takes an argument list, without a shell.
- [restrict-executable-operands] Keep an input-derived argument from being read as an option by passing it after `--` or rejecting a leading dash.
- [parse-size-limit] Apply a size limit to untrusted request bodies before buffering them for parsing.
- [escape-untrusted-output] Use the encoder for the destination context when rendering untrusted text.
  prefer: renderText(profileNote)
  avoid: renderRawHtml(profileNote)
- [untrusted-html] Sanitize user-authored HTML with a maintained sanitizer before rendering it.
- [restrict-outbound-fetch-targets] Block internal and link-local addresses when the server fetches a user-supplied URL, checking the address it connects to at each redirect.
- [validate-upload-content] Check an uploaded file's bytes against the allowed formats instead of trusting its name or declared content type.
  prefer: pdf = PdfReader(upload.stream)  # raises for a file that is not a PDF
  avoid: if upload.content_type == "application/pdf": accept(upload)
- [isolate-upload-storage] Store uploaded files outside the application's executable or directly served directories.
