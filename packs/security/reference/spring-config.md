---
surface: security
tier: edit
languages: all
paths: application*.properties, **/application*.properties, application*.yml, **/application*.yml, application*.yaml, **/application*.yaml
---

- [java-actuator-named-endpoints] List Spring Boot Actuator endpoints by name in `management.endpoints.web.exposure.include` instead of `*`.
  prefer: management.endpoints.web.exposure.include=health,info,prometheus
  avoid: management.endpoints.web.exposure.include=*
