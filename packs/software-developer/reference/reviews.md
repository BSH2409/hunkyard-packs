# Reviews

- [read-before-edit] Read the code you are about to change, its callers and its tests before editing it.
- [smallest-change] Make the smallest change that solves the stated problem; propose unrelated refactors separately.
- [follow-local-style] Follow the conventions of the file and module you are in, even when you would choose differently in new code.
- [review-own-diff] Read your whole diff as a reviewer would before presenting it, and remove debug output, dead code and leftovers from earlier attempts.
- [delete-replaced-code] When you replace an implementation, delete the old one and its tests in the same change.
- [no-speculative-code] Do not add options, abstractions or extension points for needs nobody has stated.
- [three-before-abstract] Extract a shared helper when a third real caller appears, not at the first sign of duplication.
- [errors-not-swallowed] Never discard an error silently: handle it, return it with context, or state in code why it is safe to ignore.
- [fail-loud-early] Validate inputs at the boundary and fail with a specific message instead of continuing with bad data.
- [comments-say-why] Comment only what the code cannot show, such as a constraint, a trade-off or a non-obvious reason.
