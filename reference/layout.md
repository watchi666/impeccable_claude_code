# Layout: Fix Spacing, Rhythm, and Visual Hierarchy

"Find the layout's actual problem (monotone spacing, weak hierarchy, identical card grids, the centered-stack default) and fix the structure, not the surface."

Layout problems are often the root cause of interfaces feeling "off" even when colors and fonts are fine. Space is a design material — use it with intention.

## Register

**Brand**: Asymmetric compositions, fluid spacing with `clamp()`, intentional grid-breaking for emphasis.

**Product**: Predictable grids, consistent densities, familiar navigation patterns. "Consistency IS an affordance."

## Assess Current Layout

### 1. Spacing
- Is spacing consistent or arbitrary?
- Is all spacing the same? (Monotony)
- Are related elements grouped tightly, with generous space between groups?

### 2. Visual Hierarchy
- Squint test: can you identify the hierarchy while blurring your eyes?
- Does whitespace guide the eye to what's important?
- Is hierarchy achieved through multiple dimensions or size alone?

### 3. Grid & Structure
- Is there a clear underlying structure?
- Are identical card grids used everywhere?
- Is everything centered? (The default-centered-stack is not a layout)

### 4. Rhythm & Variety
- Does the layout have visual rhythm?
- Is every section structured the same way?
- Are there intentional moments of surprise or emphasis?

### 5. Density
- Too cramped or too sparse for the content type?
- Does density match what's being displayed?

## Improve Layout Systematically

### Establish a Spacing System

Use a 4pt base scale: `4, 8, 12, 16, 24, 32, 48, 64, 96px`

Name tokens semantically (`--space-component-gap`, not `--space-16`). Use `gap` for sibling spacing. Apply `clamp()` for fluid spacing between breakpoints.

### Create Visual Rhythm

- Tight grouping for related elements (8–12px)
- Generous separation between sections (48–96px)
- Varied spacing within sections (not uniform)
- Asymmetric compositions (brand) or consistent density (product)

### Choose the Right Layout Tool

- **Flexbox**: 1D layouts (row OR column)
- **Grid**: 2D layouts where rows AND columns need coordinated control
- Don't default to Grid when Flexbox is sufficient
- Self-adjusting grid: `repeat(auto-fit, minmax(280px, 1fr))`
- Named grid areas for complex layouts

### Break Card Grid Monotony

Don't repeat the same card size and structure endlessly. Mix:
- Varied card sizes (hero card + smaller cards)
- Bento-style asymmetric grids
- List/row layouts alternating with grid sections
- Full-bleed sections between card groups

### Strengthen Visual Hierarchy

Use the fewest dimensions needed for clear hierarchy. Space alone can be enough — generous whitespace around an element draws the eye without size changes. When combining dimensions: size + weight + color + space.

Be aware of reading flow (F-pattern, Z-pattern) and create clear content groupings.

### Manage Depth & Elevation

Create a semantic z-index scale (not arbitrary numbers). Build a consistent shadow scale tied to elevation levels. Use elevation to reinforce hierarchy, not decorate.

### Optical Adjustments

If an icon or element looks wrong despite mathematically correct spacing, trust your eyes — nudge it. Optical alignment ≠ mathematical alignment.

## Never

- Use arbitrary spacing values
- Make all spacing equal throughout
- Wrap everything in cards
- Nest cards inside cards
- Use identical card grids everywhere
- Center everything by default
- Default to CSS Grid over Flexbox when Flexbox suffices
- Use arbitrary z-index values (`z-index: 9999`)

## Verify

- Squint test: hierarchy identifiable within 2 seconds
- Rhythm: tight within groups, generous between sections
- Structure: clear underlying grid or system
- Breathing room: nothing feels cramped or floating
- Consistency: spacing follows the defined scale
- Responsive: composes gracefully, doesn't just shrink
