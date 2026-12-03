# Performance

- [measure-first] Measure before optimizing, and keep the measurement that justified the change.
- [no-work-in-loops] Do not issue a query, request or file read per item inside a loop when one batched call can serve all items.
- [bound-everything] Put a limit on every collection, page, retry, queue and timeout that depends on input size.
- [timeouts-on-io] Set an explicit timeout on every network and subprocess call.
- [stream-large-data] Process large files and result sets as streams or batches instead of loading them whole into memory.
- [clear-over-clever] Prefer the clear implementation unless a measurement shows it is too slow for real inputs.
