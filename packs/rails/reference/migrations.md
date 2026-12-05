---
surface: rails
tier: edit
languages: ruby
paths: db/migrate/*.rb, db/migrate/**/*.rb
---

- [ignore-column-before-drop] Before dropping a deployed column, ship an Active Record model change that appends it to `ignored_columns`.
- [concurrent-index-dsl] When using `algorithm: :concurrently` in a PostgreSQL migration, add `disable_ddl_transaction!` to that migration class.
- [deferred-constraint-dsl] When staging validation of a PostgreSQL foreign key or check constraint, add it with `validate: false` for a later `validate_foreign_key` or `validate_check_constraint` migration.
  prefer: add_foreign_key :items, :orders, validate: false
  avoid: add_foreign_key :items, :orders
- [avoid-live-model-in-migration] When a migration changes existing rows, use SQL or a migration-local model instead of the application model.
- [make-change-reversible] When Rails cannot reverse a migration operation in `change`, use explicit `up` and `down` methods or a `reversible` block.
- [one-table-per-migration] When creating a table, keep its `create_table` in a dedicated migration with the indexes and constraints that can be installed with it.
- [timestamp-new-tables] When creating an application table, declare `t.timestamps` for its creation and update times.
