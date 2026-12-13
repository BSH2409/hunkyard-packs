---
surface: frontend
tier: edit
languages: typescript, javascript
paths: *.ios.tsx, **/*.ios.tsx, *.ios.jsx, **/*.ios.jsx, *.android.tsx, **/*.android.tsx, *.android.jsx, **/*.android.jsx, *.native.tsx, **/*.native.tsx, *.native.jsx, **/*.native.jsx
---

- [virtualize-long-lists] In React Native, render long or unbounded lists with `FlatList`, `SectionList`, or `FlashList` instead of mapping an array inside a `ScrollView`.
  prefer: <FlatList data={orders} keyExtractor={(order) => order.id} renderItem={renderOrder} />
  avoid: <ScrollView>{orders.map(renderOrder)}</ScrollView>
- [define-styles-at-module-scope] Define React Native styles with `StyleSheet.create` at module scope instead of building style objects inline during render.
- [use-theme-tokens] Read colors, spacing, and font sizes from the shared theme instead of writing raw values in components.
- [respect-safe-areas] Lay out around notches and system bars with safe-area insets instead of fixed offsets.
- [split-substantial-platform-code] Put substantial platform differences in `.ios.tsx` and `.android.tsx` files and keep `Platform.select` for small ones.
- [animate-on-ui-thread] Run React Native animations on the UI thread with Reanimated or `useNativeDriver: true`.
- [render-every-fetch-state] Render explicit loading, error, and empty states for each screen that fetches data.
