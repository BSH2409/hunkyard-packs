---
surface: architecture
tier: prompt
languages: all
---

- [estimate-design-load] Estimate peak request rate, read-to-write ratio, and data growth from stated assumptions before choosing the storage and scaling approach of a component designed for production traffic.
  prefer: 2,000 reads/s and 50 writes/s at peak; 40 GB growth a year
  avoid: choose sharded storage with no stated load
- [externalize-instance-state] Keep session and upload state in a shared store instead of local memory or disk on horizontally scaled instances.
  prefer: session stored in the shared session store
  avoid: session held in the instance's memory
- [check-shared-dependency-capacity] Check that the caches, databases, and rate-limited APIs a tier shares can absorb the added connections and requests when raising its maximum instance count.
- [spread-hot-keys] Measure the load of a key or tenant that can draw a disproportionate share of traffic, and spread or cache it before it saturates one partition or instance.
