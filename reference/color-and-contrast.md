# Color & Contrast

## Color Spaces: Use OKLCH

**Stop using HSL.** Use OKLCH instead. It's perceptually uniform — equal steps in lightness *look* equal, unlike HSL where 50% lightness in yellow looks bright while 50% in blue looks dark.

`oklch(lightness chroma hue)` — lightness 0–100%, chroma roughly 0–0.4, hue 0–360.

To build a primary color with lighter/darker variants: hold chroma+hue constant, vary lightness — but **reduce chroma as you approach white or black** (high chroma at extreme lightness looks garish).

The hue is a brand decision. Do not reach for blue (hue 250) or warm orange (hue 60) by reflex — those are AI-design defaults, not the right answer for any specific brand.

## Building Functional Palettes

### Tinted Neutrals

**Pure gray is dead.** Add a tiny chroma value (0.005–0.015) to all neutrals, hued toward the brand color. The chroma is small enough not to read as "tinted" consciously, but creates subconscious cohesion. The hue should come from THIS project's brand — not from "warm = friendly, cool = tech" formulas.

### Palette Structure

| Role | Purpose | Example |
|------|---------|---------|
| **Primary** | Brand, CTAs, key actions | 1 color, 3–5 shades |
| **Neutral** | Text, backgrounds, borders | 9–11 shade scale |
| **Semantic** | Success, error, warning, info | 4 colors, 2–3 shades each |
| **Surface** | Cards, modals, overlays | 2–3 elevation levels |

Skip secondary/tertiary unless you need them. Most apps work fine with one accent color.

### The 60-30-10 Rule (Applied Correctly)

This is about **visual weight**, not pixel count:
- **60%**: Neutral backgrounds, white space, base surfaces
- **30%**: Text, borders, inactive states
- **10%**: Accent — CTAs, highlights, focus states

Overuse kills accent power.

## Contrast & Accessibility

### WCAG Requirements

| Content Type | AA Minimum | AAA Target |
|--------------|------------|-----------|
| Body text | 4.5:1 | 7:1 |
| Large text (18px+ or 14px bold) | 3:1 | 4.5:1 |
| UI components, icons | 3:1 | 4.5:1 |
| Non-essential decorations | None | None |

Placeholder text still needs 4.5:1. That light gray placeholder everywhere? Usually fails.

### Dangerous Combinations

- Light gray text on white (#1 accessibility fail)
- **Gray text on any colored background** — use a darker shade of the background color instead
- Red text on green (or vice versa) — 8% of men can't distinguish these
- Blue text on red (vibrates visually)
- Yellow text on white (almost always fails)
- Thin light text on images (unpredictable contrast)

### Never Pure Gray or Pure Black

Pure gray and `#000` don't exist in nature. Even chroma of 0.005–0.01 is enough to feel natural. Same for dark mode backgrounds — use dark gray (oklch 12–18%), never pure black.

### Testing

Don't trust your eyes — use tools: WebAIM Contrast Checker, browser DevTools Rendering → Emulate vision deficiencies, Polypane for real-time testing.

## Theming: Light & Dark Mode

Dark mode is NOT inverted light mode. You can't just swap colors.

| Light Mode | Dark Mode |
|------------|-----------|
| Shadows for depth | Lighter surfaces for depth (no shadows) |
| Dark text on light | Light text on dark (reduce font weight slightly) |
| Vibrant accents | Desaturate accents slightly |
| White backgrounds | Dark gray (oklch 12–18%), never pure black |

In dark mode, depth comes from surface lightness. Build a 3-step surface scale where higher elevations are lighter (e.g. 15% / 20% / 25%). Reduce body font weight slightly (350 instead of 400) — light text on dark reads heavier.

### Token Hierarchy

Two layers: primitive tokens (`--blue-500`) and semantic tokens (`--color-primary: var(--blue-500)`). For dark mode, only redefine the semantic layer.

## Alpha Is A Design Smell

Heavy transparency (rgba, hsla) usually means an incomplete palette. Alpha creates unpredictable contrast and inconsistency. Define explicit overlay colors per context. Exception: focus rings and interactive states where see-through is needed.

**Avoid**: Relying on color alone to convey information. Pure black for large areas. Skipping color blindness testing.
