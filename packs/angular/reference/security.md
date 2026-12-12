---
surface: security
tier: edit
languages: typescript
paths: *.ts, **/*.ts, *.component.html, **/*.component.html
---

- [contain-sanitizer-bypass] Call `bypassSecurityTrust` methods only on values from trusted sources, with the reason stated beside the call.
- [guard-browser-globals-on-server] In server-rendered code, access `window`, `document`, and `localStorage` only behind `isPlatformBrowser` or through injected tokens.
- [keep-secrets-out-of-environment-files] Keep real secrets out of `environment.ts` files and supply them from the deployment environment.
