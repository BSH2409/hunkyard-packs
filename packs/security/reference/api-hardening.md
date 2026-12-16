---
surface: api
tier: prompt
languages: all
---

- [build-links-from-configured-origin] Build absolute URLs for emails, redirects and API responses from a configured public base URL instead of the request's `Host` or `X-Forwarded-Host` header.
  prefer: resetLink = joinUrl(config.publicBaseUrl, resetPath, token)
  avoid: resetLink = joinUrl(request.headers.host, resetPath, token)
- [uniform-account-existence-responses] Return the same status code and message whether or not the account exists in login, registration and password-reset request handlers.
  prefer: 200 "If that address is registered, a reset link is on its way" for every address
  avoid: 404 "No account with that email" for unknown addresses
- [equalize-unknown-account-work] Verify the password against a fixed dummy hash when the account is not found, so the login path takes comparable time for known and unknown accounts.
  prefer: hash = user ? user.passwordHash : DUMMY_HASH; ok = verify(password, hash) && user != null
  avoid: if (!user) return unauthorized(); ok = verify(password, user.passwordHash)
- [read-client-ip-through-trusted-proxy] Read the client address through the framework's trusted-proxy setting instead of parsing `X-Forwarded-For` directly when the address feeds rate limits, allowlists or audit records.
  prefer: limiterKey = req.ip  # with trusted proxy hops configured
  avoid: limiterKey = req.headers["x-forwarded-for"].split(",")[0]
- [limit-graphql-query-cost] Reject a GraphQL operation over a configured depth and cost limit before execution, after expanding fragments, unless the server accepts only allowlisted persisted operations.
- [count-graphql-executions-for-rate-limits] Count each aliased field and each batched operation against the limit when rate-limiting a GraphQL login, code-verification or reset field, instead of counting HTTP requests.
  prefer: limiter.consume(accountKey) inside the verifyOtp resolver
  avoid: a per-request limiter in front of /graphql as the only limit on verifyOtp
- [cap-batch-request-items] Reject a request to an endpoint that accepts an array of operations, IDs or records when it exceeds a configured maximum item count, before processing any item.
- [throttle-costly-sends] Limit per account and per destination how often an endpoint sends SMS or email or calls a metered third-party API.
- [disable-graphql-introspection] Turn off GraphQL introspection and the bundled query explorer in production configuration unless the API is published for third-party clients.
- [keep-credentials-out-of-urls] Accept API keys and bearer tokens in a request header or body instead of a URL query parameter.
  prefer: send the key in the Authorization header
  avoid: send the key as a query parameter of GET /export
- [restrict-method-override] Enable HTTP method override only for clients that cannot send the real method, limited to POST requests and an allowlist of target methods.
