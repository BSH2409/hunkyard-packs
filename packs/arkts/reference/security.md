---
surface: security
tier: edit
languages: all
paths: *.ets, **/*.ets, module.json5, **/module.json5
---

- [store-credentials-in-keystore] Store credentials in the HarmonyOS keystore instead of the Preferences API.
- [check-permission-before-use] Check a runtime permission before calling the API that needs it, with a fallback when the user denies it.
- [declare-permission-reasons] Declare each user-facing permission in `module.json5` with a reason string resource.
