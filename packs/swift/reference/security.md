---
surface: security
tier: edit
languages: swift
---

- [store-secrets-in-keychain] Store tokens, passwords, and keys in the Keychain instead of `UserDefaults`.
- [keep-ats-enabled] Keep App Transport Security enabled, adding a per-domain exception only for a named host that cannot serve HTTPS.
- [validate-external-entry-points] Validate values from deep links, the pasteboard, and push payloads before acting on them.
