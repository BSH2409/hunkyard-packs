---
surface: ruby
tier: edit
languages: ruby
---

- [fetch-required-keys] When a hash key is required by the contract, read it with `fetch` so a missing key raises at the lookup.
  prefer: limit = options.fetch(:limit)
  avoid: limit = options[:limit]
- [default-missing-keys] When only an absent key should take a fallback, use `Hash#fetch` to preserve stored `false` and `nil` values.
  prefer: enabled = options.fetch(:enabled, true)
  avoid: enabled = options[:enabled] || true
- [defer-hash-default] When a hash fallback is expensive or has side effects, supply it as a block to `fetch` so it runs only on a miss.
  prefer: settings.fetch(:path) { discover_path }
  avoid: settings.fetch(:path, discover_path)
- [allocate-mutable-hash-buckets] When missing hash keys need independent mutable buckets, allocate and store each bucket in the `Hash.new` block.
  prefer: Hash.new { |hash, key| hash[key] = [] }
  avoid: Hash.new([])
- [fetch-required-values] When reading several required keys together, use `Hash#fetch_values` so a missing key raises.
  prefer: name, email = options.fetch_values(:name, :email)
  avoid: name, email = options.values_at(:name, :email)
- [parse-iso8601] When parsing an ISO 8601 timestamp into a `Time`, use `Time.iso8601` instead of the free-form `Time.parse`.
  prefer: Time.iso8601(timestamp)
  avoid: Time.parse(timestamp)
- [use-predicate-regexp] When a regexp test needs only a boolean and callers do not use match state, use `match?`.
  prefer: token.match?(/\A[0-9]+\z/)
  avoid: !!token.match(/\A[0-9]+\z/)
