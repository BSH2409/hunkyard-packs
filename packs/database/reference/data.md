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
- [retain-table-timestamps] Retain an existing table's creation and update timestamps when simplifying it.
  prefer: orders(id, total, created_at, updated_at)
  avoid: orders(id, total)
- [use-atomic-uniqueness] Let a uniqueness constraint arbitrate insertion instead of checking existence before insertion when concurrent callers can create the same logical record.
  prefer: INSERT … ON CONFLICT DO NOTHING
  avoid: SELECT … WHERE key = ? followed by INSERT
