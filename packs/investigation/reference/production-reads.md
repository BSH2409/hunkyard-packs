---
surface: devops
tier: prompt
languages: all
---

- [read-only-identity] When inspecting production data, use credentials scoped to read-only access.
- [bound-production-queries] When querying production, set an execution deadline and restrict the scan to the smallest useful partition or time window.
- [summarize-production-evidence] When recording production findings, use aggregates or redacted excerpts that omit raw customer data.
