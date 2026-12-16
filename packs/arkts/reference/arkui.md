---
surface: frontend
tier: edit
languages: all
paths: *.ets, **/*.ets
---

- [use-state-v2-decorators] Use the V2 state decorators such as `@ComponentV2`, `@Local`, `@Param`, and `@Event` instead of V1 decorators such as `@State` and `@Prop` in new ArkUI components.
- [route-with-navigation] Route between pages with `Navigation` and `NavDestination` instead of the legacy `router` module.
- [lazy-render-large-lists] Render large lists with `LazyForEach` and a data source instead of `ForEach`.
- [keep-build-free-of-logic] Keep business logic out of `build()` and in the ViewModel that the view renders.
- [animate-transform-and-opacity] Animate `transform` and `opacity` instead of `width`, `height`, `padding`, or `margin` in ArkUI animations.
