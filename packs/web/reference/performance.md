---
surface: frontend
tier: edit
languages: all
paths: *.html, **/*.html, *.css, **/*.css, *.scss, **/*.scss, *.tsx, **/*.tsx, *.jsx, **/*.jsx, *.vue, **/*.vue, *.svelte, **/*.svelte, *.erb, **/*.erb
---

- [serve-sized-images] Serve photos near their rendered size through `srcset` and `sizes`, in a modern format such as AVIF or WebP.
- [animate-compositor-properties] Animate `transform` and `opacity` instead of `width`, `top` or `margin`, unless the surrounding layout has to move too.
  prefer: transition: transform 200ms; transform: translateY(8px)
  avoid: transition: top 200ms; top: 8px
- [prioritize-visible-images] Load below-the-fold images with `loading="lazy"` and reserve `fetchpriority="high"` for the main above-the-fold image.
- [swap-web-fonts] Declare web text fonts with `font-display: swap`, and preload only the weights the first view uses.
- [defer-third-party-scripts] Load third-party scripts with `async` or `defer`, unless one has to run before the page renders, such as a consent manager.
  prefer: <script src="chat.js" defer></script>
  avoid: <script src="chat.js"></script>
- [import-heavy-libraries-lazily] Load a heavy library that serves one interaction or route with a dynamic import at that point.
  prefer: const { Chart } = await import("chart.js")
  avoid: import { Chart } from "chart.js" in the app entry module
- [observe-element-visibility] Detect when elements enter the viewport with `IntersectionObserver` instead of a scroll event handler.
- [size-images-explicitly] Give each image explicit `width` and `height` attributes or a CSS aspect ratio so it reserves its space before loading.
  prefer: <img src="chart.webp" width="640" height="360" alt="…">
  avoid: <img src="chart.webp" alt="…">
