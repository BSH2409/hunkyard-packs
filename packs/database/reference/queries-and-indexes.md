---
surface: database
tier: prompt
languages: all
---

- [set-based-load] Load related rows with a join or a batched query instead of fetching them for each item in a loop.
  prefer: load line items by a set of order IDs
  avoid: load line items separately for each order
- [query-plan-evidence] Compare the query plan on representative data before and after changing an index for a slow query, or report that you could not.
- [keyset-pagination] Page through a large result set by the last row's ordering keys plus a unique tie-breaker instead of `OFFSET`, unless users jump to page numbers.
- [project-required-columns] Select columns explicitly in a production query that consumes a known subset of them.
  prefer: SELECT id, total FROM invoices
  avoid: SELECT * FROM invoices
- [index-filter-and-order] Put the equality columns before the sort columns in a B-tree index for a query that filters by equality and then sorts.
  prefer: INDEX (account_id, issued_at) for WHERE account_id = ? ORDER BY issued_at
  avoid: INDEX (issued_at, account_id) for WHERE account_id = ? ORDER BY issued_at
- [check-index-overlap] Check whether an existing index already supports the target query or constraint before adding an index.
- [size-connection-pools] Size each database pool so that replicas × worker processes × pool size stays below the connection limit, with headroom for operations.
- [allowlist-dynamic-query-terms] Map client-supplied sort fields and filter operators through an allowlist to known columns and operators when building a query.
  prefer: orderBy(SORTABLE_COLUMNS.fetch(params.sort))
  avoid: orderBy(params.sort)
