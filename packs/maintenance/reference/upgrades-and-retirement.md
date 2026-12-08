---
surface: devops
tier: prompt
languages: all
---

- [inspect-upgrade-compatibility] Before upgrading a dependency with breaking changes, map applicable removals or behavior changes to the project's call sites and deployment constraints.
- [exercise-upgrade-path] When release support includes in-place upgrades, verify the upgrade from a supported previous version with existing configuration and data.
- [check-dependency-necessity] When adding a runtime dependency, compare its benefit against its support, license, and update burden.
- [plan-deprecation-transition] When announcing a deprecation, state the replacement, migration steps, and conditions for ending support.
- [verify-retirement-references] Before retiring a service, verify that traffic, scheduled jobs, and operational integrations no longer depend on it.
