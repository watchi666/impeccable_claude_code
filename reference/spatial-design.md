# Spatial Design

Precision and intentionality in layout and visual hierarchy.

## Spacing Scale

Use a 4pt base (not 8pt) for granularity without awkward intermediate values:

`4, 8, 12, 16, 24, 32, 48, 64, 96px`

Apply `gap` instead of margins to eliminate collapse issues.

## Visual Hierarchy: Layer Multiple Dimensions

Never rely on a single dimension for hierarchy. Combine:
- **Size** (aim for 3:1 ratio minimum between levels)
- **Typography weight** (bold vs. regular)
- **Color contrast**
- **Positioning**
- **Whitespace**

**Squint test**: Blur your eyes and check if hierarchy remains clear — the most important element should stand out even blurred.

## Self-Adjusting Grid

```css
.grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
}
```

Creates layouts that adapt naturally based on available space without media queries.

## Container Queries

Allow components to respond to their own container width rather than viewport size. Same component can be compact in sidebars, expanded in main content areas:

```css
@container (min-width: 400px) {
  .card { flex-direction: row; }
}
```

## Two Design Contexts

**Brand design**: Asymmetric, fluid, contrast-driven. Generous whitespace (100–200px gaps), dramatic scale jumps.

**Product design**: Predictable, consistent, structural. Systematic spacing scale, clear grid alignment.

## Touch Target Expansion

Small visual elements (24px icons) need hidden expanded touch targets of at least 44px:

```css
.icon::after {
  content: '';
  position: absolute;
  inset: -10px;
}
```

## Semantic Naming

Name spacing tokens by role (`--space-component-gap`), not value (`--space-16`). Names survive design changes; values become misleading.

**Core takeaway**: Thoughtful spacing, semantic naming, and layered hierarchy create polished, functional designs.
