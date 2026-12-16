---
surface: security
tier: edit
languages: typescript, javascript
---

- [js-exec-file-argument-array] Run external programs with `execFile` or `spawn` and an argument array, leaving `shell` unset, instead of `exec`, `execSync` or `shell: true` with interpolated values.
  prefer: execFile("git", ["clone", "--", repoUrl, targetDir])
  avoid: exec(`git clone ${repoUrl} ${targetDir}`)
- [js-dom-text-sinks] Insert untrusted text with `textContent` or `createElement` and `append` instead of `innerHTML`, `outerHTML`, `insertAdjacentHTML`, `document.write` or jQuery `.html()`.
  prefer: item.textContent = comment.author; list.append(item)
  avoid: list.innerHTML += `<li>${comment.author}</li>`
- [js-escape-json-in-script] Escape `<` as `\u003c` in `JSON.stringify` output when embedding server data in an inline `<script>` element.
  prefer: JSON.stringify(state).replace(/</g, "\\u003c")
  avoid: `<script>window.__STATE__ = ${JSON.stringify(state)}</script>`
- [js-crypto-random] Generate tokens, access-granting IDs, codes and nonces with `crypto.randomBytes`, `crypto.randomUUID`, `crypto.randomInt` or `crypto.getRandomValues` instead of `Math.random` or `Date.now`.
  prefer: const resetToken = crypto.randomBytes(32).toString("base64url")
  avoid: const resetToken = Math.random().toString(36).slice(2)
- [js-parse-url-before-host-check] Parse an untrusted URL with `new URL` and compare its `origin` or `hostname` with an allowlist by equality instead of matching the string with a regex, `startsWith`, `includes` or `endsWith`.
  prefer: allowedOrigins.has(new URL(returnTo, appOrigin).origin)
  avoid: returnTo.startsWith(appOrigin)
- [js-check-navigation-scheme] Check that `new URL(value, location.href).protocol` is `http:` or `https:` before assigning an untrusted value to `location`, an `href` or `src`, or `window.open`.
  prefer: if (["http:", "https:"].includes(new URL(link, location.href).protocol)) location.assign(link)
  avoid: location.href = params.get("next")
- [js-postmessage-origin] Compare `event.origin` with the expected origin by equality at the top of a `message` listener before using `event.data`.
  prefer: if (event.origin !== trustedOrigin) return
  avoid: window.addEventListener("message", (event) => applySettings(event.data))
- [js-postmessage-target-origin] Pass the recipient's exact origin instead of `"*"` as `targetOrigin` when calling `postMessage` with data meant for one window.
  prefer: frame.contentWindow.postMessage(settings, widgetOrigin)
  avoid: frame.contentWindow.postMessage(settings, "*")
- [js-timing-safe-equal-digests] Compare secrets in Node with `crypto.timingSafeEqual` on equal-length buffers such as HMAC digests of both values instead of `===`.
  prefer: timingSafeEqual(hmac(key, given), hmac(key, expected))
  avoid: given === expected
- [js-own-key-lookups] Hold values keyed by untrusted strings in a `Map`, or check `Object.hasOwn` before reading, instead of indexing a plain object with the key.
  prefer: const handler = handlers.get(action); if (!handler) throw new UnknownAction(action)
  avoid: const handler = handlers[req.body.action]; handler(req)
- [js-dispatch-instead-of-eval] Select behaviour for untrusted input from a fixed map of functions or a parser instead of `eval`, `new Function`, a string passed to `setTimeout`, or `node:vm`, which is not a sandbox.
  prefer: const result = operations.get(req.body.op)?.(left, right)
  avoid: const result = vm.runInNewContext(req.body.formula, { left, right })
- [js-express-trust-proxy-hops] Set Express `trust proxy` to the number of proxy hops or the proxies' addresses instead of `true` when the app reads `req.ip`, `req.protocol` or `req.hostname` behind a reverse proxy.
  prefer: app.set("trust proxy", 1)
  avoid: app.set("trust proxy", true)
