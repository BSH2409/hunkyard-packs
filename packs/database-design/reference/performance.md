# Query performance

- [no-n-plus-one] Load the associations a loop will use up front instead of querying once per row.
- [select-needed] Select only the columns and rows the code uses; avoid unbounded SELECT * on wide or large tables.
- [explain-new-queries] Check the query plan of a new or changed query against production-sized data before shipping it.
- [batch-writes] Insert, update and delete many rows in bounded batches, not one statement per row and not one unbounded statement.
- [short-transactions] Keep transactions short and free of user interaction and network calls.
- [consistent-lock-order] Acquire row locks in one consistent order across the codebase to avoid deadlocks.
- [count-carefully] Avoid exact counts over large tables on hot paths; use an existence check, a limit or a maintained counter.
