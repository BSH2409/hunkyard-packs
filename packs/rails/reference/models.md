---
surface: rails
tier: edit
languages: ruby
paths: app/models/*.rb, app/models/**/*.rb, app/queries/*.rb, app/queries/**/*.rb, app/controllers/*.rb, app/controllers/**/*.rb, app/services/*.rb, app/services/**/*.rb
---

- [preload-rails-associations] When eager loading associations through separate queries, attach `preload` to the parent relation.
  prefer: orders = Order.preload(:items)
  avoid: orders = Order.all
- [includes-rails-associations] When an `includes` relation filters on an included table with a SQL string, name the table in `references`.
  prefer: Order.includes(:items).where("items.active = ?", true).references(:items)
  avoid: Order.includes(:items).where("items.active = ?", true)
- [pin-enum-values] When adding a persisted Active Record enum, declare an explicit value mapping instead of an array whose order determines stored integers.
  prefer: enum :status, { pending: 0, ready: 1 }
  avoid: enum :status, [:pending, :ready]
- [normalize-model-attributes] In Rails 7.1 or later, use Active Record’s `normalizes` when assignment and hash-based queries need the same attribute normalization.
  prefer: normalizes :email, with: ->(email) { email.strip.downcase }
  avoid: before_validation { self.email = email.strip.downcase }
- [call-external-effects-explicitly] When a Rails model change requires a call to an external system, invoke it from the owning operation instead of an Active Record callback.
- [preserve-query-chainability] When a query method is meant to support further Active Record filters, return its relation before materializing it.
  prefer: Order.where(state: :open)
  avoid: Order.where(state: :open).to_a
- [project-stored-columns] When a query needs only stored column values from an unloaded relation, use `pluck` instead of building each record.
  prefer: Order.where(active: true).pluck(:reference)
  avoid: Order.where(active: true).map(&:reference)
- [query-missing-association] When filtering for records with no matching association, use `where.missing` with that association.
  prefer: Order.where.missing(:receipt)
  avoid: Order.left_joins(:receipt).where(receipts: { id: nil })
- [batch-unordered-records] When processing a large Active Record relation whose results need no custom order, use `find_each` to bound the number of loaded records.
  prefer: Order.where(active: true).find_each(&reindex)
  avoid: Order.where(active: true).each(&reindex)
- [prepend-destroy-guard] When a `before_destroy` guard reads dependents that Rails would destroy, register it with `prepend: true`.
  prefer: before_destroy :ensure_deletable, prepend: true
  avoid: before_destroy :ensure_deletable
- [use-active-model-form] When a non-persisted object needs Rails form naming and validations, include `ActiveModel::Model`.
- [bind-active-record-values] Pass dynamic values to Active Record SQL fragments as bind parameters instead of interpolating them.
  prefer: where("name = ?", name)
  avoid: where("name = '#{name}'")
