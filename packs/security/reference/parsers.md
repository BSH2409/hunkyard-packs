---
surface: security
tier: prompt
languages: all
---

- [decode-untrusted-as-data] Decode untrusted bytes with a data-only format such as JSON or a schema-bound parser instead of a native object deserializer that can instantiate arbitrary types.
  prefer: json.loads(body), yaml.safe_load(text)
  avoid: pickle.loads(body), yaml.load(text, Loader=yaml.Loader)
- [pass-template-values-as-data] Pass untrusted values to a server-side template as render variables and keep the template source a constant chosen by application code.
  prefer: render_template_string("Hello {{ name }}", name=name)
  avoid: render_template_string("Hello " + name)
- [disable-xml-external-entities] Configure an XML parser to reject DOCTYPE declarations, or to resolve no external entities when the format needs a DTD, before parsing XML from outside the application.
  prefer: factory.setFeature(DISALLOW_DOCTYPE_DECL, true); factory.newDocumentBuilder().parse(input)
  avoid: DocumentBuilderFactory.newInstance().newDocumentBuilder().parse(input)
- [bind-raw-orm-fragments] Pass request-derived values through the bind-argument form of an ORM's raw-SQL API instead of its trusted-fragment marker or its unsafe variant.
  prefer: Model.where("name = ?", name)
  avoid: Model.where("name = '#{name}'")
- [coerce-query-filter-scalars] Convert each request value to its expected scalar type before placing it in a document-store query or a keyword-argument ORM filter.
  prefer: users.findOne({ email: String(body.email) })
  avoid: users.findOne({ email: body.email })
- [redirect-to-known-targets] Redirect to a destination chosen from server-side configuration, or to a local path accepted by the framework's same-host check, when a request parameter names the destination.
  prefer: redirect_to url_from(params[:return_to]) || root_url
  avoid: redirect_to params[:return_to]
- [bound-untrusted-regex-matching] Match untrusted input with a linear-time regex engine, or with an input length limit and a match timeout, when the pattern has nested or overlapping quantifiers.
  prefer: RE2 or a non-backtracking engine for the pattern
  avoid: /^(\w+\s?)+$/.test(untrustedInput)
- [match-the-entire-value] Anchor a validation regex to the whole input with a full-match API or absolute anchors instead of line anchors or a prefix match.
  prefer: re.fullmatch(r"[a-z0-9-]+", slug)
  avoid: re.match(r"[a-z0-9-]+", slug)
- [block-prototype-keys] Skip the keys `__proto__`, `constructor` and `prototype` when a JavaScript merge, clone or set-by-path helper copies keys from untrusted input.
  prefer: if (key === "__proto__" || key === "constructor" || key === "prototype") continue;
  avoid: for (const key in source) target[key] = merge(target[key], source[key])
- [neutralize-log-line-breaks] Write untrusted values to logs as structured fields, or with CR and LF escaped, instead of concatenating them into a plain-text log line.
  prefer: logger.info("login failed", { username })
  avoid: logger.info("login failed for " + username)
