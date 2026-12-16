---
surface: frontend
tier: edit
languages: typescript, javascript
paths: *.tsx, **/*.tsx, *.jsx, **/*.jsx, **/hooks/*.ts, **/hooks/**/*.ts, **/hooks/*.js, **/hooks/**/*.js
---

- [call-hooks-unconditionally] Call hooks at the top level of a component or custom hook, before any early return, loop, or condition.
- [list-every-effect-dependency] Include every reactive value an effect, memoized value, or memoized callback reads in its dependency array.
- [clean-up-effects] Return a cleanup that cancels what an effect starts when it subscribes, starts a timer, adds a listener, or starts a request.
  prefer: return () => controller.abort()
  avoid: an effect that starts fetch(url) with no cleanup
- [reserve-effects-for-external-sync] Use `useEffect` only to synchronize with systems outside React, and run user-triggered work in event handlers.
  prefer: function handleSubmit() { onSaved(draft) }
  avoid: useEffect(() => { if (isSubmitted) onSaved(draft) }, [isSubmitted])
- [update-state-from-previous] Pass an updater function to the setter when new state depends on the previous state.
  prefer: setCount((count) => count + 1)
  avoid: setCount(count + 1)
- [memoize-with-reason] Add `useMemo` or `useCallback` only for a value passed to a memoized child, used as another hook's dependency, or measured as expensive.
- [keep-refs-out-of-render] Read and write `ref.current` in effects and event handlers instead of during render.
- [subscribe-with-sync-external-store] Subscribe to state held outside React with `useSyncExternalStore` instead of copying it into state from an effect.
