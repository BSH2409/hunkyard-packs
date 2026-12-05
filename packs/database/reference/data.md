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
  prefer: amount_minor INTEGER
  avoid: amount FLOAT
- [type-temporal-columns] Store calendar dates and timestamps in the database's temporal types instead of text.
  prefer: service_date DATE
  avoid: service_date TEXT
- [retain-table-timestamps] When simplifying an existing table, retain its creation and update timestamps.
  prefer: orders(id, total, created_at, updated_at)
  avoid: orders(id, total)
- [use-atomic-uniqueness] When concurrent callers can create the same logical record, let a uniqueness constraint arbitrate insertion instead of checking existence before insertion.
  prefer: INSERT … ON CONFLICT DO NOTHING
  avoid: SELECT … WHERE key = ? followed by INSERT
