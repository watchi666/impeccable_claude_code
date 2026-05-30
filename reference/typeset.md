# Typeset: Improve Typography

"Good typography is invisible; bad typography is distracting." Replace generic defaults with intentional, brand-aligned typefaces using deliberate contrast and scalable sizing.

## Register

**Brand**: Replace generic defaults (Inter, Roboto, system fallback at flat scale) with type that reflects the brand. Run font selection per `brand.md`. Fluid `clamp()` scale with ≥1.25 ratio between steps.

**Product**: System fonts and familiar sans stacks work here. One tuned family carries the UI with fixed rem scale and 1.125–1.2 ratio between steps.

## Assess Current Typography

**Font choices**:
- Are invisible defaults (Inter, Roboto, Arial, Open Sans, system defaults) in use when personality matters?
- Does the font match brand personality?
- Too many font families? (More than 2–3 creates problems)

**Hierarchy**:
- Can headings, body, and captions be distinguished at a glance?
- Are font sizes too similar? (14px, 15px, 16px = muddy hierarchy)
- Are weight contrasts sufficiently strong?

**Sizing & scale**:
- Is there a consistent type scale or arbitrary sizing?
- Does body text meet minimum readability (16px+)?
- Is sizing strategy appropriate? (Fixed rem for app UIs; fluid `clamp()` for marketing headings)

**Readability**:
- Line lengths comfortable (45–75ch ideal)?
- Is line-height appropriate for font and context?
- Is text-to-background contrast sufficient?

**Consistency**:
- Are same-role elements styled identically throughout?
- Are font weights used consistently by role?
- Is letter-spacing intentional or default?

## Improve Typography Systematically

### Font Selection

- Choose fonts reflecting brand personality
- Pair with genuine contrast (serif + sans, geometric + humanist) or single family in multiple weights
- Ensure web fonts prevent layout shift: `font-display: swap`, metric-matched fallbacks

### Establish Hierarchy

Five sizes cover most needs: caption, secondary, body, subheading, heading.

Use consistent ratio between levels (1.25, 1.333, or 1.5). "Combine dimensions: Size + weight + color + space for strong hierarchy. Don't rely on size alone."

- App UIs: fixed rem-based scale, optionally adjusted at 1–2 breakpoints
- Marketing/content: fluid `clamp()` for headings; fixed body text

### Fix Readability

- `max-width: 65ch` on text containers
- Line-height: tighter for headings (1.1–1.2), looser for body (1.5–1.7)
- Increase line-height slightly for light-on-dark text
- Body text minimum 16px / 1rem
- `text-wrap: balance` on headings to prevent orphans

### Refine Details

- `font-variant-numeric: tabular-nums` for data tables and aligned numbers
- Semantic token names (`--text-body`, `--text-heading`), not value names (`--font-16`)
- `font-kerning: normal` and consider OpenType features (ligatures, small caps)
- Letter-spacing: slightly open for small caps/uppercase, tight for display

### Weight Consistency

- Define clear roles for each weight and maintain them consistently
- Maximum 3–4 weights (Regular, Medium, Semibold, Bold is sufficient)
- Load only weights actually used

## Never

- Use more than 2–3 font families
- Pick sizes arbitrarily — commit to a scale
- Set body text below 16px
- Use decorative/display fonts for body text
- Disable browser zoom (`user-scalable=no`)
- Use `px` for font sizes — use `rem` to respect user settings
- Default to Inter/Roboto/Open Sans when personality matters
- Pair similar-but-not-identical fonts (two geometric sans-serifs)

## Verify Typography Improvements

- **Hierarchy**: Can heading vs body vs caption be identified instantly?
- **Readability**: Is body text comfortable for extended reading?
- **Consistency**: Are same-role elements styled identically throughout?
- **Personality**: Does typography reflect the brand?
- **Performance**: Are web fonts loading efficiently without layout shift?
- **Accessibility**: Does text meet WCAG contrast ratios? Is it zoomable to 200%?
