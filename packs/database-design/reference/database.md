# Database

- [constraints-in-db] Enforce integrity in the database with NOT NULL, foreign key, unique and check constraints, not only in application code.
- [unique-needs-index] Back every uniqueness rule with a unique index; an application-level check alone loses races.
- [index-foreign-keys] Index foreign key columns and every column used to filter or join in a frequent query.
- [timestamps] Give every table created_at and updated_at columns.
- [precise-types] Choose the narrowest correct type: exact decimals for money, timestamps with time zone, enums or lookup tables for fixed sets.
- [no-encoded-columns] Do not store several values in one delimited or positional column; use columns, a child table or a typed JSON column with validation.
- [additive-migrations] Change a live schema in backward-compatible steps: add, backfill, switch readers and writers, then remove in a later release.
- [reversible-migrations] Write each migration with a working rollback, or state in it why it cannot be reversed.
- [no-long-locks] Avoid migrations that hold a long table lock: build indexes concurrently and backfill in batches outside the schema change.
- [migration-no-app-code] Do not call application models from a migration; use SQL or a model defined inside the migration.
- [soft-delete-deliberate] Add soft deletion only with a stated need, and include the deleted marker in unique indexes and default queries.
- [one-table-per-migration] Create each table in its own migration, together with its indexes and constraints.
