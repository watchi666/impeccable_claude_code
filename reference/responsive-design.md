# Responsive Design

## Mobile-First Approach

Use `min-width` media queries, not desktop-first `max-width`. Desktop-first forces mobile browsers to load unnecessary styling then override it.

**Content-driven breakpoints**: Don't target specific devices. Start narrow, stretch until design breaks, add breakpoint there. Three standard breakpoints (640, 768, 1024px) typically suffice. `clamp()` offers fluid alternatives without breakpoints.

## Input Method Matters More Than Screen Size

Screen size doesn't tell you input method. Use:
- `@media (pointer: coarse)` — touch users
- `@media (hover: none)` — no hover capability

**Never rely on hover for functionality.** Touch users can't hover.

## Touch Targets

Minimum 44×44px for all interactive elements. Small visual elements (like 24px icons) need hidden expanded touch targets via padding or pseudo-elements:

```css
.icon-btn::after {
  content: '';
  position: absolute;
  inset: -10px;
}
```

## Notched Devices

Use `env(safe-area-inset-*)` with fallbacks, paired with `viewport-fit=cover` in your meta tag:

```html
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
```

```css
padding-bottom: max(1rem, env(safe-area-inset-bottom));
```

## Responsive Images

```html
<img
  srcset="image-400.webp 400w, image-800.webp 800w, image-1200.webp 1200w"
  sizes="(max-width: 640px) 100vw, (max-width: 1024px) 50vw, 33vw"
  src="image-800.webp"
  alt="..."
>
```

Use `<picture>` for art direction (different crops per breakpoint).

## Self-Adjusting Grids

```css
.grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
}
```

Adapts naturally without media queries.

## Testing Reality

Test on actual devices — not only DevTools. Emulation misses: actual touch interactions, real CPU/memory constraints, network latency patterns, and OS-level text size settings.
