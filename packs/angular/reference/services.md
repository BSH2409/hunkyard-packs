---
surface: architecture
tier: edit
languages: typescript
paths: *.ts, **/*.ts
---

- [inject-with-inject-function] In new Angular classes, obtain dependencies with `inject()` instead of constructor parameters.
  prefer: private http = inject(HttpClient);
  avoid: constructor(private http: HttpClient) {}
- [provide-values-through-tokens] Provide non-class dependencies such as URLs and settings through an `InjectionToken`.
  prefer: private apiUrl = inject(API_URL);
  avoid: a hard-coded API base URL string in the service
- [tie-subscriptions-to-destroy] Tie manual subscriptions to the owner's lifetime with `takeUntilDestroyed`.
- [choose-flattening-operator] Flatten request streams with `switchMap` when a new value cancels the previous request, `exhaustMap` for submissions, and `mergeMap` for independent parallel requests.
  prefer: search$.pipe(switchMap((term) => this.api.search(term)))
  avoid: search$.pipe(mergeMap((term) => this.api.search(term)))
- [catch-stream-errors] Handle errors in observable pipelines with `catchError` so a failure does not end the stream unnoticed.
- [attach-auth-in-interceptor] Attach auth tokens to requests through an HTTP interceptor instead of in individual service calls.
- [guard-lazy-routes-with-can-match] Guard lazy-loaded routes that unauthorized users should not download with `canMatch`.
