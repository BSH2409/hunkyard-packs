---
surface: frontend
tier: edit
languages: all
paths: *.html, **/*.html, *.css, **/*.css, *.scss, **/*.scss, *.tsx, **/*.tsx, *.jsx, **/*.jsx, *.vue, **/*.vue, *.svelte, **/*.svelte, *.erb, **/*.erb
---

- [size-images-explicitly] Give each image explicit `width` and `height` attributes or a CSS aspect ratio so it reserves its space before loading.
  prefer: <img src="chart.webp" width="640" height="360" alt="…">
  avoid: <img src="chart.webp" alt="…">
- [prioritize-visible-images] Load below-the-fold images with `loading="lazy"` and reserve `fetchpriority="high"` for the main above-the-fold image.
- [serve-sized-images] Serve images near their rendered size through `srcset` and `sizes`, in a modern format such as AVIF or WebP.
- [swap-web-fonts] Declare web fonts with `font-display: swap` and preload only the weights the first view uses.
- [animate-compositor-properties] Animate `transform` and `opacity` instead of layout properties such as `width`, `top`, or `margin`.
  prefer: transition: transform 200ms; transform: translateY(8px)
  avoid: transition: top 200ms; top: 8px
- [defer-third-party-scripts] Load third-party scripts with `async` or `defer`.
  prefer: chat widget script tag with the defer attribute
  avoid: chat widget script tag that blocks parsing
- [import-heavy-libraries-lazily] When a heavy library serves one interaction or route, load it with a dynamic import at that point.
  prefer: const { Chart } = await import("chart.js")
  avoid: import { Chart } from "chart.js" in the app entry module
- [observe-element-visibility] Detect when elements enter the viewport with `IntersectionObserver` instead of a scroll event handler.
