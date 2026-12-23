---
surface: architecture
tier: prompt
---

- [inject-with-inject-function] Obtain dependencies with `inject()` instead of constructor parameters in new Angular classes.
  prefer: private http = inject(HttpClient);
  avoid: constructor(private http: HttpClient) {}
- [provide-values-through-tokens] Provide non-class dependencies such as URLs and settings through an `InjectionToken`.
  prefer: private apiUrl = inject(API_URL);
  avoid: private apiUrl = '/api/v1';
- [tie-subscriptions-to-destroy] Tie manual subscriptions to the owner's lifetime with `takeUntilDestroyed`.
- [choose-flattening-operator] Flatten request streams with `switchMap` when a new value cancels the previous request, `exhaustMap` for submissions, and `mergeMap` for independent parallel requests.
  prefer: search$.pipe(switchMap((term) => this.api.search(term)))
  avoid: search$.pipe(mergeMap((term) => this.api.search(term)))
- [catch-stream-errors] Put `catchError` on the inner request inside `switchMap` or a similar operator, so that one failed request does not end the outer stream.
- [attach-auth-in-interceptor] Attach bearer tokens through an HTTP interceptor only for requests to the configured API origin.
- [authorize-server-resources] Enforce authorization for protected resources on the server even when Angular routes use a `canMatch` guard.
