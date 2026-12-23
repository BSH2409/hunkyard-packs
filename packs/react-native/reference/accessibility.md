---
surface: frontend
tier: edit
languages: typescript, javascript
paths: *.ios.tsx, **/*.ios.tsx, *.ios.jsx, **/*.ios.jsx, *.android.tsx, **/*.android.tsx, *.android.jsx, **/*.android.jsx, *.native.tsx, **/*.native.tsx, *.native.jsx, **/*.native.jsx
---

- [gate-motion-on-reduce-motion] Skip non-essential animation when the system reports that reduce motion is enabled.
- [label-icon-touchables] Give each icon-only touchable an `accessibilityRole` and an `accessibilityLabel`.
  prefer: <Pressable accessibilityRole="button" accessibilityLabel="Close" onPress={close}><CloseIcon /></Pressable>
  avoid: <Pressable onPress={close}><CloseIcon /></Pressable>
- [expose-control-state] Communicate disabled, selected, checked, and expanded states through `accessibilityState`.
- [size-touch-targets] Make touch targets at least 44 by 44 points, using `hitSlop` to enlarge small controls.
- [allow-font-scaling] Let text containers grow with the user's font scale instead of fixing heights that clip scaled text.
