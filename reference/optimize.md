# Optimize: UI Performance

"Performance is a feature. Identify the actual bottleneck for THIS interface, fix it, then measure. Don't optimize what isn't slow."

Measure before and after. Premature optimization wastes time.

## Assess Performance Issues

Measure first:
- Core Web Vitals (LCP, FID/INP, CLS)
- Load times and time-to-interactive
- Bundle sizes (JS, CSS, images)
- Runtime performance (frame drops, long tasks)
- Network behavior (request count, payload sizes)

## Optimize Images

- Use modern formats: WebP for photos, AVIF where supported, SVG for icons
- Responsive `srcset` with width descriptors and `sizes` attributes
- Lazy-load below-the-fold images: `loading="lazy"`
- Explicit `width` and `height` attributes to prevent CLS
- Compress: aim for <100KB for hero images, <20KB for thumbnails

## Reduce JavaScript Bundle

- Code splitting: load only what the current route needs
- Tree shaking: eliminate unused exports (ensure `"sideEffects": false` in package.json)
- Audit dependencies: `import-cost` or `bundlephobia.com` for size impact
- Defer non-critical scripts: `<script defer>` or dynamic `import()`
- Remove dead code and unused imports

## Optimize CSS

- Remove unused styles (PurgeCSS for Tailwind projects)
- Avoid `@import` in CSS (creates sequential requests)
- Critical CSS inline in `<head>`, rest deferred
- No `!important` chains — they prevent efficient cascade resolution

## Optimize Fonts

- `font-display: swap` for body fonts (immediate render with FOUT)
- `font-display: optional` for decorative fonts (skip if slow)
- Preload critical weights: `<link rel="preload" as="font">`
- Variable fonts for 3+ weights from the same family
- Metric-matched fallbacks to minimize layout shift

## Rendering Performance

### Avoid Layout Thrashing

Batch DOM reads before writes. Reading and then writing layout properties in a loop forces the browser to recalculate layout on every iteration:

```js
// BAD: Forces recalculate on every iteration
elements.forEach(el => { el.style.height = el.offsetHeight + 10 + 'px' })

// GOOD: Read all, then write all
const heights = elements.map(el => el.offsetHeight)
elements.forEach((el, i) => { el.style.height = heights[i] + 10 + 'px' })
```

### GPU-Accelerated Properties

Animate only `transform` and `opacity` — they run on the compositor thread without triggering layout or paint. Never animate: `width`, `height`, `top`, `left`, `padding`, `margin`, `border`.

### CSS Containment

```css
.card { contain: layout style; }
.feed-item { content-visibility: auto; contain-intrinsic-size: 200px; }
```

`content-visibility: auto` skips rendering off-screen content until needed — huge gains for long pages.

### Virtual Scrolling

For lists of 500+ items, render only visible rows. Libraries: `@tanstack/react-virtual`, `react-window`. Never render 10,000 DOM nodes.

## Animation Performance

- Target 60fps; if dropping below 50fps, simplify the effect
- Add `will-change: transform` before animation starts, remove it after
- Use `requestAnimationFrame` for JavaScript-driven animation
- Bound expensive effects (blur, filter, shadow) to small areas — full-screen blur at 60fps is hard

## React/Framework Optimization

- `React.memo` and `useMemo` for expensive renders — but profile first
- `useCallback` for stable function references in dependency arrays
- `React.lazy` + `Suspense` for route-based code splitting
- `startTransition` for non-urgent state updates
- Profiler DevTools to identify what's actually slow (don't guess)

## Core Web Vitals

**LCP < 2.5s**: Optimize the largest image/text block. Preload hero images. Server-side render above-fold content.

**INP < 200ms**: Reduce JavaScript execution. Break long tasks with `setTimeout(fn, 0)` or `scheduler.yield()`. Use `startTransition` for non-urgent updates.

**CLS < 0.1**: Reserve space for images (`width`/`height` attributes). Avoid inserting content above existing content. No layout shift from web fonts (use fallbacks).

## Network Optimization

- HTTP/2 or HTTP/3 (multiplexing eliminates connection overhead)
- Aggressive caching headers for static assets (hashed filenames)
- Preconnect to third-party origins: `<link rel="preconnect">`
- Avoid render-blocking third-party scripts — defer or load async

## Never

- Optimize without measurement data
- Sacrifice accessibility for performance
- Use `will-change` on every element — it creates new stacking contexts and consumes GPU memory
- Lazy-load above-fold content
- Assume desktop performance represents mobile (test on real mid-range devices)

## Verify

Test on real devices with realistic network conditions (3G throttling, not fiber). Run Lighthouse, WebPageTest, or Chrome DevTools Performance panel. Compare before/after with the same measurement method.
