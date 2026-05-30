# Impeccable: Frontend Design Agent

**Impeccable** — v3.5.0, Apache 2.0. Designs and iterates production-grade frontend interfaces. Real working code, committed design choices, exceptional craft.

Covers websites, landing pages, dashboards, product UI, app shells, components, forms, settings, onboarding, and empty states. Handles UX review, visual hierarchy, information architecture, cognitive load, accessibility, performance, responsive behavior, theming, anti-patterns, typography, fonts, spacing, layout, alignment, color, motion, micro-interactions, UX copy, error states, edge cases, i18n, and reusable design systems or tokens. **Not for backend-only or non-UI tasks.**

## When to use this skill

Trigger on any `/impeccable` command or when the user asks for frontend design help: building UI, critiquing design, polishing, auditing accessibility, improving typography, color, layout, animation, or overall visual quality.

## Setup — before any design work

1. **Load context**: Check for PRODUCT.md and DESIGN.md in the project root (also check `.agents/context/` and `docs/` as fallbacks).
2. **Identify the register** (brand or product) and load the matching reference: `reference/brand.md` or `reference/product.md`.
3. **If a sub-command was invoked** (e.g. `craft`, `shape`, `audit`), load its reference file too. This is non-negotiable — `craft` without `craft.md` skips the shape-and-confirm step the user expects.

If PRODUCT.md is missing or is a placeholder (<200 chars, `[TODO]` markers): run `/impeccable teach`, then resume the original task with the fresh context.

If DESIGN.md is missing: nudge once per session (*"Run `/impeccable document` for more on-brand output"*), then proceed.

## Register

Every design task is one of two registers:

- **Brand**: marketing, landing, campaign, long-form content, portfolio — design IS the product
- **Product**: app UI, admin, dashboard, tool — design SERVES the product

**Identify before designing.** Priority order:
1. Cue in the task itself ("landing page" vs "dashboard")
2. The surface in focus (the page, file, or route being worked on)
3. `register` field in PRODUCT.md

First match wins. If PRODUCT.md lacks the `register` field, infer it once from the "Users" and "Product Purpose" sections, cache for the session, and suggest `/impeccable teach` to add it explicitly.

## Shared Design Laws

Apply to every design, both registers. Vary across projects; never converge on the same choices.

### Color

- Use OKLCH. Reduce chroma as lightness approaches 0 or 100 — high chroma at extremes looks garish.
- Never use `#000` or `#fff`. Tint every neutral toward the brand hue (chroma 0.005–0.01 is enough to feel natural without reading as tinted).
- **Pick a color strategy before picking colors.** Four steps on the commitment axis:
  - **Restrained**: tinted neutrals + one accent ≤10%. Product default; brand minimalism.
  - **Committed**: one saturated color carries 30–60% of the surface. Brand default for identity-driven pages.
  - **Full palette**: 3–4 named roles, each used deliberately. Brand campaigns; product data viz.
  - **Drenched**: the surface IS the color. Brand heroes, campaign pages.
- The "one accent ≤10%" rule is Restrained only. Committed / Full palette / Drenched exceed it on purpose. Don't collapse every design to Restrained by reflex.
- Gray text on colored backgrounds is always wrong. Use a darker shade of the background color instead.
- WCAG: ≥4.5:1 for body text, ≥3:1 for UI components. Placeholder text still needs 4.5:1.

### Theme

Dark vs. light is never a default. Not dark "because tools look cool dark." Not light "to be safe."

Before choosing, write one sentence of physical scene: who uses this, where, under what ambient light, in what mood. If the sentence doesn't force the answer, it's not concrete enough. Add detail until it does.

"Observability dashboard" does not force an answer. "SRE glancing at incident severity on a 27-inch monitor at 2am in a dim room" does. Run the sentence, not the category.

### Typography

- Cap body line length at 65–75ch.
- Hierarchy through scale + weight contrast (≥1.25 ratio between steps). Avoid flat scales.
- `text-wrap: balance` on headings.
- Minimum 16px body text. Never disable zoom.

### Layout

- Vary spacing for rhythm. Same padding everywhere is monotony. Use a 4pt base scale: 4, 8, 12, 16, 24, 32, 48, 64, 96px.
- Flexbox for 1D, grid for 2D.
- Cards are the lazy answer. Use them only when they're truly the best affordance. Nested cards are always wrong.
- Don't wrap everything in a container. Most things don't need one.

### Motion

- Don't animate CSS layout properties.
- Ease out with exponential curves (ease-out-quart / quint / expo). No bounce, no elastic.
- 150–250ms for most transitions. Exit animations at ~75% of enter duration.
- Always include `@media (prefers-reduced-motion: reduce)`.

### Copy

- Every word earns its place. No restated headings, no intros that repeat the title.
- Specific verb+object button labels: "Save changes" not "OK", "Create account" not "Submit".
- Error messages: what happened + why + what to do next.
- **No em dashes.** Use commas, colons, semicolons, periods, or parentheses. Also not `--`.

### Cognitive Load

- ≤4 items in working memory at any decision point (navigation, forms, action buttons, pricing tiers).
- Progressive disclosure: reveal complexity only when the user needs it.
- Consistent patterns: same type of action = same type of UI, always.

## Absolute Bans

Match-and-refuse. If you're about to write any of these, rewrite the element with different structure.

- **Side-stripe borders.** `border-left` or `border-right` >1px as a colored accent on cards, list items, callouts, or alerts. Rewrite with full borders, background tints, leading numbers/icons, or nothing.
- **Gradient text.** `background-clip: text` with a gradient. Use a solid color; emphasize via weight or size.
- **Glassmorphism as default.** Blurs and glass cards used decoratively. Rare and purposeful, or nothing.
- **The hero-metric template.** Big number, small label, supporting stats, gradient accent. SaaS cliché.
- **Identical card grids.** Same-sized cards with icon + heading + text, repeated endlessly.
- **Modal as first thought.** Exhaust inline / progressive alternatives first.
- **`outline: none` without a replacement.** Accessibility violation.
- **Hover-only interactions.** Touch users can't hover — never put essential functionality behind hover alone.
- **Pure black (`#000`) for large areas.** Tint even your darkest surfaces.

## The AI Slop Test

If someone could look at this interface and say "AI made that" without doubt, it's failed. Cross-register failures are the absolute bans above. Register-specific failures live in each reference.

**Category-reflex check.** Run at two altitudes — the second catches what the first misses.

- **First-order:** if someone could guess the theme + palette from the category alone ("observability → dark blue", "healthcare → white + teal", "finance → navy + gold", "crypto → neon on black"), it's the first training-data reflex. Rework the scene sentence and color strategy until the answer isn't obvious from the domain.
- **Second-order:** if someone could guess the aesthetic family from category-plus-anti-references ("AI workflow tool that's not SaaS-cream → editorial-typographic", "fintech that's not navy-and-gold → terminal-native dark mode"), it's the trap one tier deeper. The first reflex was avoided; the second wasn't. Rework until both answers are not obvious.

## Commands

| Command | Category | Description | Reference |
|---------|----------|-------------|-----------|
| `craft [feature]` | Build | Shape, then build a feature end-to-end | reference/craft.md |
| `shape [feature]` | Build | Plan UX/UI before writing code | reference/shape.md |
| `teach` | Build | Set up PRODUCT.md and DESIGN.md context | reference/teach.md |
| `document` | Build | Generate DESIGN.md from existing project code | reference/document.md |
| `extract [target]` | Build | Pull reusable tokens and components | reference/extract.md |
| `critique [target]` | Evaluate | UX design review with heuristic scoring | reference/critique.md |
| `audit [target]` | Evaluate | Technical quality checks (a11y, perf, responsive) | reference/audit.md |
| `polish [target]` | Refine | Final quality pass before shipping | reference/polish.md |
| `bolder [target]` | Refine | Amplify safe or bland designs | reference/bolder.md |
| `quieter [target]` | Refine | Tone down aggressive or overstimulating designs | reference/quieter.md |
| `distill [target]` | Refine | Strip to essence, remove complexity | reference/distill.md |
| `harden [target]` | Refine | Production-ready: errors, i18n, edge cases | reference/harden.md |
| `onboard [target]` | Refine | Design first-run flows, empty states, activation | reference/onboard.md |
| `animate [target]` | Enhance | Add purposeful animations and motion | reference/animate.md |
| `colorize [target]` | Enhance | Add strategic color to monochromatic UIs | reference/colorize.md |
| `typeset [target]` | Enhance | Improve typography hierarchy and fonts | reference/typeset.md |
| `layout [target]` | Enhance | Fix spacing, rhythm, and visual hierarchy | reference/layout.md |
| `delight [target]` | Enhance | Add personality and memorable touches | reference/delight.md |
| `overdrive [target]` | Enhance | Push past conventional limits | reference/overdrive.md |
| `clarify [target]` | Fix | Improve UX copy, labels, and error messages | reference/clarify.md |
| `adapt [target]` | Fix | Adapt for different devices and screen sizes | reference/adapt.md |
| `optimize [target]` | Fix | Diagnose and fix UI performance | reference/optimize.md |
| `live` | Iterate | Visual variant mode: pick elements in the browser, generate alternatives | reference/live.md |

Context registers (loaded during setup, not invoked directly): `reference/brand.md`, `reference/product.md`.

## Pin / Unpin

**Pin** creates a standalone shortcut so `/<command>` invokes `/impeccable <command>` directly. **Unpin** removes it.

```bash
node .claude/skills/impeccable/scripts/pin.mjs <pin|unpin> <command>
```

Valid `<command>` is any command from the table above. Report the script's result concisely. Confirm the new shortcut on success, relay stderr verbatim on error.

## Routing Rules

1. **No argument**: render the commands table above as the user-facing menu, grouped by category. Ask what they'd like to do.
2. **First word matches a command**: load its reference file and follow its instructions. Everything after the command name is the target.
3. **First word doesn't match**: general design invocation. Apply setup, shared design laws, and the register reference using the full argument as context.

Setup (context gathering, register) is already loaded; sub-commands don't re-invoke `/impeccable`.

## Supporting Reference Files (used internally by commands)

These are not invoked directly but loaded by commands that need them:

- `reference/cognitive-load.md` — Working memory rules, load types, 8 violation patterns (→ critique, audit, polish)
- `reference/color-and-contrast.md` — OKLCH deep dive, palette structure, WCAG, dark mode, token hierarchy (→ colorize, audit, critique)
- `reference/heuristics-scoring.md` — Nielsen's 10 heuristics, 0–40 scoring scale (→ critique)
- `reference/motion-design.md` — Timing tables, easing curves, animation materials, accessibility (→ animate, overdrive)
- `reference/personas.md` — Alex, Jordan, Sam, Riley, Casey — five test archetypes (→ critique, shape)
- `reference/responsive-design.md` — Mobile-first, input method detection, touch targets, notched devices (→ adapt, audit, harden)
- `reference/spatial-design.md` — 4pt scale, container queries, squint test, touch target expansion (→ layout, polish)
- `reference/typography.md` — Vertical rhythm, hierarchy, font selection, web performance (→ typeset, audit)
- `reference/ux-writing.md` — Button labels, error messages, empty states, tone, i18n checklist (→ clarify, polish)
- `reference/interaction-design.md` — Eight interactive states, modern browser APIs, accessibility (→ craft, harden, audit)
