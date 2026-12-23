---
surface: rails
tier: edit
languages: ruby
paths: db/migrate/*.rb, db/migrate/**/*.rb
---

- [ignore-column-before-drop] Add a column to the model's `ignored_columns` and deploy that before the migration that drops the column.
- [concurrent-index-dsl] Call `disable_ddl_transaction!` in a PostgreSQL migration that uses `algorithm: :concurrently`.
- [deferred-constraint-dsl] Add a foreign key or check constraint to a large live PostgreSQL table with `validate: false`, and validate it in a later migration.
  prefer: add_foreign_key :items, :orders, validate: false; later: validate_foreign_key :items, :orders
  avoid: add_foreign_key :items, :orders
- [avoid-live-model-in-migration] Use SQL or a migration-local model instead of the application model when a migration changes existing rows.
- [make-change-reversible] Write `up` and `down`, or a `reversible` block, for a migration operation that Rails cannot reverse in `change`.
- [one-table-per-migration] Create each new table in its own migration, together with its indexes and constraints.
- [timestamp-new-tables] Give each new application table `t.timestamps`.
