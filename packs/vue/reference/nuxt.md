---
surface: frontend
tier: edit
languages: typescript, javascript
paths: nuxt.config.ts, app/**, server/**, pages/**, components/**, composables/**, layouts/**, middleware/**, plugins/**
---

- [fetch-first-paint-with-use-fetch] In a Nuxt app, load data rendered on first paint with `useFetch` or `useAsyncData`, and use `$fetch` for event-driven requests.
- [share-ssr-state-with-use-state] In a Nuxt app, share state across components with `useState` or Pinia instead of a module-scope ref, which leaks between server requests.
  prefer: const cart = useState('cart', () => [])
  avoid: export const cart = ref([])
- [keep-secrets-in-private-runtime-config] Keep secrets in root `runtimeConfig` keys instead of `runtimeConfig.public` or `app.config.ts`.
- [validate-server-route-input] Read Nitro route input with validating readers instead of raw `readBody` or `getQuery`.
  prefer: await readValidatedBody(event, bidSchema.parse)
  avoid: await readBody(event)
- [forward-cookies-on-ssr-fetch] When a server-side fetch needs the user's session, forward the incoming request's cookies with `useRequestFetch`.
- [use-middleware-route-args] In Nuxt route middleware, use the `to` and `from` arguments instead of calling `useRoute()`.
- [keep-server-middleware-passive] Keep Nitro server middleware to setting `event.context` and headers without returning a response.
- [keep-page-meta-static] Pass only static values to `definePageMeta`.
