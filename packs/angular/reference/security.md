---
surface: security
tier: prompt
---

- [contain-sanitizer-bypass] Call `bypassSecurityTrust` methods only on values your own code builds or has sanitized, with the reason stated beside the call.
- [guard-browser-globals-on-server] Access `window`, `document` and `localStorage` only in event handlers, in `afterNextRender` or behind `isPlatformBrowser` in server-rendered Angular code.
- [keep-secrets-out-of-environment-files] Keep secrets out of `environment.ts` and the rest of the browser bundle, and call the service that needs them from the server.
