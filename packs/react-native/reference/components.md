---
surface: frontend
tier: edit
languages: typescript, javascript
paths: *.ios.tsx, **/*.ios.tsx, *.ios.jsx, **/*.ios.jsx, *.android.tsx, **/*.android.tsx, *.android.jsx, **/*.android.jsx, *.native.tsx, **/*.native.tsx, *.native.jsx, **/*.native.jsx
---

- [use-theme-tokens] Read colors, spacing and font sizes from the project's theme, when it has one, instead of writing raw values in components.
- [split-substantial-platform-code] Put substantial platform differences in `.ios.tsx` and `.android.tsx` files and keep `Platform.select` for small ones.
- [virtualize-long-lists] Render long or unbounded lists with `FlatList`, `SectionList`, or `FlashList` instead of mapping an array inside a `ScrollView` in React Native.
  prefer: <FlatList data={orders} keyExtractor={(order) => order.id} renderItem={({ item }) => <OrderRow order={item} />} />
  avoid: <ScrollView>{orders.map((order) => <OrderRow key={order.id} order={order} />)}</ScrollView>
- [define-styles-at-module-scope] Define static React Native styles with `StyleSheet.create` at module scope, and keep only values computed at runtime inline.
- [respect-safe-areas] Lay out around notches and system bars with safe-area insets instead of fixed offsets.
- [animate-on-ui-thread] Animate `transform` and `opacity` with `useNativeDriver: true`, and other properties with Reanimated when the project uses it.
- [render-every-fetch-state] Render loading, error and empty states in each new screen that fetches data.
