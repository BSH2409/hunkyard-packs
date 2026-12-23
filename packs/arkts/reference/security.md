---
surface: security
tier: edit
languages: all
paths: *.ets, **/*.ets, module.json5, **/module.json5
---

- [store-credentials-in-keystore] Store passwords and tokens with Asset Store Kit, and cryptographic keys in HUKS, instead of the Preferences API.
- [check-permission-before-use] Check a runtime permission before calling the API that needs it, and handle the case where the user denies it.
- [declare-permission-reasons] Give each permission the user has to grant a reason string resource in `module.json5`.
