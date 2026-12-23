---
surface: frontend
tier: edit
languages: all
paths: *.ets, **/*.ets
---

- [use-state-v2-decorators] Use V2 state decorators such as `@ComponentV2`, `@Local`, `@Param` and `@Event` instead of `@State` and `@Prop` in new ArkUI components, unless the page around them is built on V1.
- [keep-build-free-of-logic] Keep business logic out of `build()`, in the state or ViewModel class the component reads.
- [route-with-navigation] Route with `Navigation` and `NavDestination` instead of the legacy `router` module in new apps, and follow the module an existing app uses.
- [lazy-render-large-lists] Render a list that can outgrow the screen with `LazyForEach`, or with `Repeat` and `virtualScroll` in a `@ComponentV2`, instead of `ForEach`.
- [animate-transform-and-opacity] Animate `translate`, `scale` and `opacity` instead of `width`, `height`, `padding` or `margin` in ArkUI, unless the surrounding layout has to move too.
