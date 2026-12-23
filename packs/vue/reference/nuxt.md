---
surface: frontend
tier: prompt
---

- [fetch-first-paint-with-use-fetch] Load data rendered on first paint with `useFetch` or `useAsyncData`, and use `$fetch` for event-driven requests in a Nuxt app.
- [share-ssr-state-with-use-state] Share state across components with `useState` or Pinia instead of a module-scope ref, which leaks between server requests in a Nuxt app.
  prefer: const cart = useState('cart', () => [])
  avoid: export const cart = ref([])
- [keep-secrets-in-private-runtime-config] Keep secrets in root `runtimeConfig` keys instead of `runtimeConfig.public` or `app.config.ts`.
- [validate-server-route-input] Read Nitro route input with validating readers instead of raw `readBody` or `getQuery`.
  prefer: await readValidatedBody(event, bidSchema.parse)
  avoid: await readBody(event)
- [forward-cookies-on-ssr-fetch] Use `useFetch` with a relative URL, or `useRequestFetch`, instead of `$fetch` for a server-rendered request that needs the user's cookies.
- [use-middleware-route-args] Use the `to` and `from` arguments instead of calling `useRoute()` in Nuxt route middleware.
- [keep-server-middleware-passive] Keep Nitro server middleware to setting `event.context` and headers or throwing an error, without returning a response.
- [keep-page-meta-static] Pass `definePageMeta` only values that do not refer to component state, because the compiler hoists it out of the component.
