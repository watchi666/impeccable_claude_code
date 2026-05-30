# Brand Register

When design functions as the product itself — brand sites, landing pages, marketing materials, campaign pages, portfolios, long-form content — "the deliverable is the design itself; a visitor's impression is the thing being made."

## The Brand Slop Test

"If someone could look at this and say 'AI made that' without hesitation, it's failed."

Distinctiveness matters: visitors should question the creation method, not identify the AI tool. Name your visual reference aesthetic before committing (Klim-style, Stripe-minimal, Liquid-Death acid-maximalism) and reject inappropriate lane-drifting.

## Typography

### Font Selection Procedure

1. Extract three brand-voice words from the brief (concrete, physical descriptors — not "modern", "clean", "friendly")
2. List three reflexive font choices, then reject them if they appear on the reflex-reject list
3. Browse real font catalogs with voice words as anchors; find fonts that match the physical objects in your descriptors
4. Cross-check against reflex choices; restart if selections align with defaults

### Reflex-Reject Fonts

Fraunces, Newsreader, Lora, Crimson variants, Playfair Display, Cormorant variants, Syne, IBM Plex variants, Space Mono, Space Grotesk, Inter, DM Sans, DM Serif variants, Outfit, Plus Jakarta Sans, Instrument variants.

### Reflex-Reject Aesthetic Lanes

**Editorial-typographic**: display serif (often italic) + small mono labels + ruled separators. This aesthetic is saturated and template-adjacent — reject on non-magazine briefs.

### Pairing Strategies

- Editorial/luxury: display serif + sans body
- Tech/dev tools: committed single sans with tight tracking and weight contrast
- Consumer/food/travel: warmer pairings (humanist sans + script/display serif)
- Creative studios: rule-breaking encouraged

"A single well-chosen family with committed weight/size contrast is stronger than a timid display+body pair." Use two families only when the brand voice demands it.

### Scale

Modular scales with ≥1.25 ratio between steps. Fluid `clamp()` for headings. For light text on dark backgrounds, add 0.05–0.1 to line-height.

## Color

Brand surfaces permit Committed, Full Palette, and Drenched approaches. Name a real reference before picking a strategy. Palette functions as voice — calm and restless brands require different mechanics. Avoid cultural-symbol palettes; let cultural reading emerge from typography, imagery, and copy instead.

## Layout

- Asymmetric compositions intentional; break grids for emphasis
- Fluid spacing via `clamp()` with varied rhythm
- Strict visible grids acceptable as voice choice
- Avoid defaulting to centered stacks
- `grid-template-columns: repeat(auto-fit, minmax(280px, 1fr))` for responsive cards

## Imagery

Brand surfaces lean on imagery. Briefs implying imagery (restaurants, hotels, magazines, fashion, travel, food, photography, hobbyist communities) require actual imagery. "Zero images is a bug, not a design choice."

For greenfield work: use stock imagery from Unsplash; verify URLs before referencing. Search for "the brand's physical object, not the generic category." One decisive hero image beats multiple mediocre ones. Alt text carries voice, not just description.

## Motion

Well-orchestrated page-load with staggered reveals beats scattered micro-interactions. Some tech-minimal brands skip entrance motion entirely as voice. Collapse/expand sections: transition `grid-template-rows` not `height`.

## Brand Bans (on top of shared absolute bans)

- Monospace as lazy technical shorthand
- Large rounded-corner icons above headings
- Single-family selections by reflex, not voice
- All-caps body copy
- Timid palettes and average layouts
- Zero imagery on image-requiring briefs
- Defaulting to editorial aesthetics on non-magazine briefs
- Repeated tiny uppercase tracked labels

## Brand Permissions

- Ambitious first-load motion
- Single-purpose viewports with deliberate pacing
- Typographic risk (oversized display type, unexpected italics, mixed cases)
- Unexpected color strategies
- Art direction varying per section
