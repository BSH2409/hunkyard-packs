---
surface: security
tier: edit
languages: ruby
---

- [ruby-allowlist-dynamic-dispatch] Look up a class or method that request input selects in a fixed hash of permitted values instead of passing the input to `constantize`, `const_get`, `send` or `public_send`.
  prefer: EXPORTERS.fetch(params[:format]).new(report)
  avoid: "#{params[:format].camelize}Exporter".constantize.new(report)
- [ruby-safe-load-yaml] Parse YAML with `YAML.safe_load` or `YAML.safe_load_file` and a `permitted_classes` list of the classes the document needs instead of `YAML.unsafe_load`.
  prefer: YAML.safe_load(text, permitted_classes: [Date, Symbol])
  avoid: YAML.unsafe_load(text)
- [ruby-split-command-arguments] Pass the program and each argument as separate strings to `system`, `spawn`, `IO.popen` or `Open3` methods instead of interpolating values into one command string or backticks.
  prefer: system("convert", upload_path, thumbnail_path)
  avoid: system("convert #{upload_path} #{thumbnail_path}")
- [ruby-build-markup-with-helpers] Build markup around untrusted values with `content_tag`, `tag`, `safe_join` or `sanitize` instead of calling `html_safe` or `raw` on a string that interpolates them.
  prefer: safe_join([content_tag(:strong, user.name), " joined"])
  avoid: "<strong>#{user.name}</strong> joined".html_safe
- [ruby-anchor-validation-regexps] Anchor a regexp that validates a whole value with `\A` and `\z` instead of `^` and `$`.
  prefer: slug.match?(/\A[a-z0-9-]+\z/)
  avoid: slug.match?(/^[a-z0-9-]+$/)
- [ruby-securerandom-tokens] Generate tokens, reset codes and session identifiers with `SecureRandom` instead of `rand`, `Random.new`, `Array#sample` or a digest of the time.
  prefer: SecureRandom.urlsafe_base64(32)
  avoid: Array.new(32) { ALPHABET.sample }.join
- [ruby-secure-compare] Compare tokens, signatures and API keys with `ActiveSupport::SecurityUtils.secure_compare`, `Rack::Utils.secure_compare` or `OpenSSL.secure_compare` instead of `==`.
  prefer: ActiveSupport::SecurityUtils.secure_compare(expected_signature, given_signature)
  avoid: expected_signature == given_signature
- [ruby-regexp-timeout] Pass a finite `timeout:` to `Regexp.new`, or set `Regexp.timeout`, when a backtracking-prone pattern matches untrusted input on Ruby 3.2 or later.
  prefer: Regexp.new(pattern, timeout: 0.1)
  avoid: Regexp.new(pattern)
