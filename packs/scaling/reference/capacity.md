---
surface: architecture
tier: prompt
languages: all
---

- [estimate-design-load] When designing a component for production traffic, estimate peak request rate, read-to-write ratio, and data growth from stated assumptions before choosing its storage and scaling approach.
  prefer: 2,000 reads/s and 50 writes/s at peak; 40 GB growth a year
  avoid: choose sharded storage with no stated load
- [externalize-instance-state] On horizontally scaled instances, keep session and upload state in a shared store instead of local memory or disk.
  prefer: session stored in the shared session store
  avoid: session held in the instance's memory
- [check-shared-dependency-capacity] When raising a tier's maximum instance count, check that the caches, databases, and rate-limited APIs it shares can absorb the added connections and requests.
- [spread-hot-keys] When one key or tenant can draw a disproportionate share of traffic, measure its load and spread or cache it before it saturates one partition or instance.
