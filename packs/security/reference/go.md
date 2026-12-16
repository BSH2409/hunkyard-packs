---
surface: security
tier: edit
languages: go
---

- [go-open-in-root] Open a file named by untrusted input with `os.OpenInRoot` or an `os.Root` instead of `os.Open(filepath.Join(base, name))` in modules targeting Go 1.24 or later.
  prefer: file, err := os.OpenInRoot(uploadDir, name)
  avoid: file, err := os.Open(filepath.Join(uploadDir, name))
- [go-html-template-for-html] Render output served as HTML with `html/template` instead of `text/template` or `fmt.Fprintf`.
- [go-keep-input-out-of-template-types] Pass untrusted strings to `html/template` as plain `string` values instead of converting them to `template.HTML`, `template.JS`, `template.URL` or `template.HTMLAttr`.
  prefer: tmpl.Execute(w, map[string]any{"Bio": user.Bio})
  avoid: tmpl.Execute(w, map[string]any{"Bio": template.HTML(user.Bio)})
- [go-crypto-rand-tokens] Generate unguessable tokens, keys and nonces with `crypto/rand` instead of `math/rand` or `math/rand/v2`.
  prefer: token := rand.Text() // crypto/rand, Go 1.24+
  avoid: token := strconv.Itoa(rand.Int()) // math/rand
- [go-constant-time-compare] Compare MACs with `hmac.Equal` and other secret byte strings with `subtle.ConstantTimeCompare` instead of `==` or `bytes.Equal`.
  prefer: hmac.Equal(expectedMAC, givenMAC)
  avoid: bytes.Equal(expectedMAC, givenMAC)
- [go-http-server-timeouts] Serve from an `http.Server` with `ReadHeaderTimeout` set instead of calling `http.ListenAndServe` when the listener accepts untrusted connections.
  prefer: srv := &http.Server{Addr: addr, Handler: mux, ReadHeaderTimeout: 5 * time.Second}
  avoid: http.ListenAndServe(addr, mux)
- [go-verify-ssh-host-keys] Set `ssh.ClientConfig.HostKeyCallback` to a `knownhosts.New` callback or `ssh.FixedHostKey` instead of `ssh.InsecureIgnoreHostKey()`.
  prefer: HostKeyCallback: ssh.FixedHostKey(serverKey)
  avoid: HostKeyCallback: ssh.InsecureIgnoreHostKey()
- [go-parse-integers-at-width] Parse a number bound for a sized integer with `strconv.ParseInt` or `ParseUint` at that bit size instead of converting the result of `strconv.Atoi`, so out-of-range input fails instead of wrapping.
  prefer: count, err := strconv.ParseInt(text, 10, 32)
  avoid: count, _ := strconv.Atoi(text); size := int32(count)
- [go-private-pprof] Register `net/http/pprof` handlers on a separate mux served from a loopback or authenticated listener instead of importing the package into a binary that serves `http.DefaultServeMux` publicly.
