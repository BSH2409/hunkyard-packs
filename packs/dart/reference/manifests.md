---
surface: security
tier: edit
languages: all
paths: AndroidManifest.xml, **/AndroidManifest.xml, Info.plist, **/Info.plist
---

- [unexport-internal-components] Set `android:exported="false"` on activities, services, and receivers that other apps do not need to start.
- [declare-needed-permissions-only] Declare only the permissions and usage descriptions that a shipped feature uses.
- [disallow-arbitrary-loads] Keep `NSAllowsArbitraryLoads` off and cleartext traffic disabled, with exceptions limited to named hosts.
