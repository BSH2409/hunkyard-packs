---
surface: rails
tier: edit
languages: ruby
paths: app/models/*.rb, app/models/**/*.rb, app/queries/*.rb, app/queries/**/*.rb, app/controllers/*.rb, app/controllers/**/*.rb, app/services/*.rb, app/services/**/*.rb
---

- [call-external-effects-explicitly] Call an external system from the service that changes the model instead of from an Active Record callback.
- [includes-rails-associations] Name the table in `references` when an `includes` relation filters on an included table with a SQL string.
  prefer: Order.includes(:items).where("items.active = ?", true).references(:items)
  avoid: Order.includes(:items).where("items.active = ?", true)
- [pin-enum-values] Declare an explicit value mapping instead of an array whose order determines stored integers when adding a persisted Active Record enum.
  prefer: enum :status, { pending: 0, ready: 1 }
  avoid: enum :status, [:pending, :ready]
- [normalize-model-attributes] Use Active Record's `normalizes` when assignment and hash-based queries need the same attribute normalization in Rails 7.1 or later.
  prefer: normalizes :email, with: ->(email) { email.strip.downcase }
  avoid: before_validation { self.email = email.strip.downcase }
- [preserve-query-chainability] Return an unloaded relation from a query method whose callers filter it further.
  prefer: Order.where(state: :open)
  avoid: Order.where(state: :open).to_a
- [project-stored-columns] Use `pluck` instead of building records when a query needs only stored column values.
  prefer: Order.where(active: true).pluck(:reference)
  avoid: Order.where(active: true).map(&:reference)
- [query-missing-association] Find records that have no associated record with `where.missing`.
  prefer: Order.where.missing(:receipt)
  avoid: Order.left_joins(:receipt).where(receipts: { id: nil })
- [batch-unordered-records] Use `find_each` to bound the number of loaded records when processing a large Active Record relation whose results need no custom order.
  prefer: Order.where(active: true).find_each(&reindex)
  avoid: Order.where(active: true).each(&reindex)
- [prepend-destroy-guard] Register a `before_destroy` guard with `prepend: true` when it reads dependents that Rails would destroy.
  prefer: before_destroy :ensure_deletable, prepend: true
  avoid: before_destroy :ensure_deletable
- [use-active-model-form] Include `ActiveModel::Model` when a non-persisted object needs Rails form naming and validations.
- [preload-rails-associations] Preload the associations that a loop or view reads, on the relation that loads the parents.
  prefer: Order.preload(:items).each { |order| total(order.items) }
  avoid: Order.all.each { |order| total(order.items) }
- [bind-active-record-values] Pass dynamic values to Active Record SQL fragments as bind parameters instead of interpolating them.
  prefer: where("name = ?", name)
  avoid: where("name = '#{name}'")
