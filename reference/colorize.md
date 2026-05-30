# Colorize: Add Strategic Color

"Strategic color beats rainbow vomit." More color ≠ better.

## Register First

**Brand**: Palette functions as brand voice. Select strategy (Restrained / Committed / Full palette / Drenched) with specific dosage rules. Name a real reference before picking.

**Product**: Semantic-first and almost always Restrained. "Accent color is reserved for primary action, current selection, and state indicators. Not decoration."

## Assess Color Opportunity

Identify:
- Color absence in current state (grayscale, single timid accent, flat neutrals)
- Missed opportunities for meaning or hierarchy
- Domain and audience context
- Existing brand colors and their current usage

## Plan Color Strategy

Choose 2–4 colors beyond neutrals. Establish balance:
- **Dominant** (60%): neutrals, backgrounds, base surfaces
- **Secondary** (30%): text, borders, inactive states
- **Accent** (10%): CTAs, highlights, focus states

## Introduce Color Strategically

**Semantic Color** (product-first, always):
- Success: green tones
- Error: red/pink tones
- Warning: orange/amber
- Info: blue tones
- Neutral: gray/slate for inactive states

**Accent Color Application**: Primary CTA, active/selected state, focus rings. Apply the accent ≤10% (Restrained), or commit fully (Committed/Full/Drenched) — choose deliberately.

**Backgrounds & Surfaces**: Build 3-step surface scale. In dark mode: depth via lightness, not shadow (15% / 20% / 25% OKLCH lightness).

**Data Visualization**: Each series needs a distinct, accessible color. Test for colorblind accessibility.

**Borders & Accents**: Never `border-left` or `border-right` >1px as a colored stripe. Use full borders, background tints, or nothing.

**Typography Color**: Primary text near 90% lightness in dark mode, near 10% in light. Gray text on colored backgrounds is always wrong — use a darker shade of the background color.

## Balance & Refinement

Maintain hierarchy: dominant → secondary → accent. Audit every use of the accent color — if it appears more than 10% of the surface (Restrained), you're overusing it.

## Accessibility

- Body text: ≥4.5:1 contrast
- UI components: ≥3:1
- Never use color as the sole indicator of meaning
- Test with vision deficiency emulation

## Absolute Prohibitions

- `border-left` or `border-right` >1px as colored accent stripes
- Every color in the rainbow without semantic roles
- Gray text on colored backgrounds
- Pure gray neutrals (tint toward brand hue)
- Pure black or pure white for large areas
- WCAG contrast violations
- Color as sole differentiator (also use shape, label, icon)
- Making everything colorful at once
