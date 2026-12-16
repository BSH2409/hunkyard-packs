---
surface: ruby
tier: edit
languages: ruby
---

- [fetch-required-keys] Read a hash key the contract requires with `fetch`, so a missing key raises at the lookup.
  prefer: limit = options.fetch(:limit)
  avoid: limit = options[:limit]
- [default-missing-keys] Use `Hash#fetch` to preserve stored `false` and `nil` values when only an absent key should take a fallback.
  prefer: enabled = options.fetch(:enabled, true)
  avoid: enabled = options[:enabled] || true
- [defer-hash-default] Supply an expensive or side-effecting hash fallback as a block to `fetch`, so it runs only on a miss.
  prefer: settings.fetch(:path) { discover_path }
  avoid: settings.fetch(:path, discover_path)
- [allocate-mutable-hash-buckets] Allocate and store each bucket in the `Hash.new` block when missing hash keys need independent mutable buckets.
  prefer: Hash.new { |hash, key| hash[key] = [] }
  avoid: Hash.new([])
- [fetch-required-values] Use `Hash#fetch_values` so a missing key raises when reading several required keys together.
  prefer: name, email = options.fetch_values(:name, :email)
  avoid: name, email = options.values_at(:name, :email)
- [parse-iso8601] Use `Time.iso8601` instead of the free-form `Time.parse` when parsing an ISO 8601 timestamp into a `Time`.
  prefer: Time.iso8601(timestamp)
  avoid: Time.parse(timestamp)
- [use-predicate-regexp] Use `match?` when a regexp test needs only a boolean and callers do not use match state.
  prefer: token.match?(/\A[0-9]+\z/)
  avoid: !!token.match(/\A[0-9]+\z/)
