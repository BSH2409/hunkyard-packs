---
surface: database
tier: prompt
languages: all
---

- [set-based-load] Load related rows with a join or a batched query instead of fetching them for each item in a loop.
  prefer: load line items by a set of order IDs
  avoid: load line items separately for each order
- [query-plan-evidence] Inspect the query plan against a representative dataset when changing an index for a slow query.
- [keyset-pagination] Page by the last row's ordering keys with a unique tie-breaker when a large result set needs sequential pages.
- [project-required-columns] Select columns explicitly in a production query that consumes a known subset of them.
  prefer: SELECT id, total FROM invoices
  avoid: SELECT * FROM invoices
- [index-filter-and-order] Put the equality keys before the ordering keys when designing a B-tree index for an equality filter followed by sorting.
  prefer: INDEX (account_id, issued_at) for WHERE account_id = ? ORDER BY issued_at
  avoid: INDEX (issued_at, account_id) for WHERE account_id = ? ORDER BY issued_at
- [check-index-overlap] Check whether an existing index already supports the target query or constraint before adding an index.
- [size-connection-pools] Keep the sum across maximum replica counts and worker processes within the connection budget left after reserving operational headroom when configuring database pools.
- [allowlist-dynamic-query-terms] Map client-supplied sort fields and filter operators through an allowlist to known columns and operators when building a query.
  prefer: orderBy(SORTABLE_COLUMNS.fetch(params.sort))
  avoid: orderBy(params.sort)
