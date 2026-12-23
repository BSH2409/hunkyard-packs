---
surface: database
tier: prompt
languages: all
---

- [schema-constraints] Enforce relational invariants with database constraints instead of relying on application validation alone.
- [foreign-key-deletes] Declare the intended delete action on each new foreign key.
  prefer: REFERENCES accounts(id) ON DELETE RESTRICT
  avoid: REFERENCES accounts(id)
- [use-exact-money-columns] Store monetary amounts in exact decimal columns or integer columns denominated in a defined minor unit.
  prefer: amount NUMERIC(12, 2)
  avoid: amount FLOAT
- [type-temporal-columns] Store calendar dates and timestamps in the database's temporal types instead of text.
  prefer: service_date DATE
  avoid: service_date TEXT
- [retain-table-timestamps] Keep an existing table's creation and update timestamps when dropping its unused columns.
  prefer: orders(id, total, created_at, updated_at)
  avoid: orders(id, total)
- [use-atomic-uniqueness] Let a uniqueness constraint decide which concurrent insert wins instead of checking for an existing row first.
  prefer: INSERT … ON CONFLICT (source_event_id) DO NOTHING
  avoid: SELECT … WHERE source_event_id = ? followed by INSERT
