---
surface: rails
tier: edit
languages: ruby
paths: db/migrate/*.rb, db/migrate/**/*.rb
---

- [ignore-column-before-drop] Ship an Active Record model change that appends a deployed column to `ignored_columns` before dropping it.
- [concurrent-index-dsl] Add `disable_ddl_transaction!` to that migration class when using `algorithm: :concurrently` in a PostgreSQL migration.
- [deferred-constraint-dsl] Add a PostgreSQL foreign key or check constraint with `validate: false`, validating it later with `validate_foreign_key` or `validate_check_constraint`, when staging its validation.
  prefer: add_foreign_key :items, :orders, validate: false
  avoid: add_foreign_key :items, :orders
- [avoid-live-model-in-migration] Use SQL or a migration-local model instead of the application model when a migration changes existing rows.
- [make-change-reversible] Use explicit `up` and `down` methods or a `reversible` block when Rails cannot reverse a migration operation in `change`.
- [one-table-per-migration] Keep a new table's `create_table` in a dedicated migration, with the indexes and constraints that can be installed with it.
- [timestamp-new-tables] Declare `t.timestamps` for creation and update times when creating an application table.
