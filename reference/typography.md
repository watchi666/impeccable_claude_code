# Typography

## Core Principles

**Vertical Rhythm**: Line-height serves as the base unit for all spacing. With `line-height: 1.5` on 16px type (24px computed), all spacing should use 24px multiples for visual harmony.

**Hierarchy**: Fewer sizes with more contrast beats many similar sizes. A five-level system (xs, sm, base, lg, xl+) typically suffices. Use ratios: 1.25 (minor third), 1.333 (perfect fourth), or 1.5 (perfect fifth).

**Readability**: Use `ch` units for character-based measures: `max-width: 65ch`. For light text on dark backgrounds, increase line-height by 0.05–0.1, add letter-spacing (0.01–0.02em), and optionally step body weight up one notch.

## Font Selection

Resist reflexive choices — tech products don't need serifs for warmth, "modern" doesn't mean geometric sans-serif.

**Pairing strategy**: Often you don't need a second font. One family in multiple weights creates cleaner hierarchy. When pairing, contrast on structural, personality, or proportional axes.

**System fonts** (`-apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif`) offer instant loading and native appearance. Valid choice for product UI.

## Web Font Performance

- `font-display: swap` — immediate visibility, accepts FOUT
- `font-display: optional` — zero layout shift on slow networks
- Preload only critical weights
- Variable fonts for 3+ weights from the same family

## Two Contexts

**Brand/Marketing**: Fluid `clamp()` scaling with ≥1.25 ratio between hierarchy steps. Distinctive typefaces that embody brand character.

```css
h1 { font-size: clamp(2rem, 5vw, 4rem); }
```

**Product/UI**: Fixed `rem` scales with 1.125–1.2 ratios. One well-tuned sans-serif family across the interface. Never fluid type in app UIs — it changes at unpredictable moments.

## Implementation

- **5-size type scale**: caption, secondary, body, subheading, heading
- **3–4 weights maximum** per family; load only what you use
- `max-width: 65ch` on text containers
- Line-height: 1.1–1.2 for headings, 1.5–1.7 for body
- Semantic token names: `--text-body`, not `--text-16`
- `text-wrap: balance` on headings to avoid orphaned words

## Modern Techniques

- **OpenType features**: tabular numbers for data, small caps, ligatures
- **`font-variant-numeric: tabular-nums`** for aligned numbers in tables
- **`text-wrap: pretty`** for paragraph orphan control (Chrome 117+)

## Accessibility

- Minimum 16px body text
- Never disable zoom (`user-scalable=no` is a violation)
- Use `rem`/`em` for font sizing, not `px` — respects user browser settings
- 44px+ touch targets for text links
