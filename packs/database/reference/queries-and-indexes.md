---
surface: database
tier: prompt
languages: all
---

- [set-based-load] When a loop fetches related rows for each item, load those rows with a join or a batched query.
  prefer: load line items by a set of order IDs
  avoid: load line items separately for each order
- [query-plan-evidence] When changing an index for a slow query, inspect the query plan against a representative dataset.
- [keyset-pagination] When a large result set needs sequential pages, page by the last row's ordering keys with a unique tie-breaker.
- [project-required-columns] When a production query consumes a known subset of columns, select those columns explicitly.
  prefer: SELECT id, total FROM invoices
  avoid: SELECT * FROM invoices
- [index-filter-and-order] When designing a B-tree index for an equality filter followed by sorting, put the equality keys before the ordering keys.
  prefer: INDEX (account_id, issued_at) for WHERE account_id = ? ORDER BY issued_at
  avoid: INDEX (issued_at, account_id) for WHERE account_id = ? ORDER BY issued_at
- [check-index-overlap] Before adding an index, check whether an existing index already supports the target query or constraint.
- [size-connection-pools] When configuring database pools, keep the sum across maximum replica counts and worker processes within the connection budget left after reserving operational headroom.
- [allowlist-dynamic-query-terms] When building a query from client-supplied sort fields or filter operators, map each one through an allowlist to a known column or operator.
  prefer: orderBy(SORTABLE_COLUMNS.fetch(params.sort))
  avoid: orderBy(params.sort)
