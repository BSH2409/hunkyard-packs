---
surface: security
tier: prompt
---

- [contain-sanitizer-bypass] Call `bypassSecurityTrust` methods only on values from trusted sources, with the reason stated beside the call.
- [guard-browser-globals-on-server] Access `window`, `document`, and `localStorage` only behind `isPlatformBrowser` or through injected tokens in server-rendered code.
- [keep-secrets-out-of-environment-files] Keep real secrets out of `environment.ts` files and supply them from the deployment environment.
