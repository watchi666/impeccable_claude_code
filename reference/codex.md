# Codex: Visual Direction Flow

Visual direction process between shape confirmation and code. Requires native image generation in the harness. If unavailable, craft.md skips this entirely.

This flow is mandatory when the harness supports image generation. Do not compress or skip steps. Each step is a user gate.

## Step A: Direction Questions

After the shape brief is confirmed, ask 2–3 focused visual direction questions. These are not about content or scope (shape covered that), but about the visual feel.

Cover:

- **Atmosphere**: What physical space or material does this remind you of? (e.g., "a well-lit workshop", "a linen-textured wall", "a clean newspaper"). Concrete, not abstract.
- **Density**: How much breathing room? Dense and information-rich, or spacious and image-led?
- **Signature move**: One distinctive visual element that makes this design recognizable. Not a gimmick; a committed choice (e.g., oversized type, full-bleed photography, visible grid lines, a single dominant color).

Use assert-then-confirm when PRODUCT.md already implies the answer. Open questions only for genuinely ambiguous directions.

Wait for user answers before proceeding.

## Step B: Palette Confirmation

Based on the shape brief's color strategy and the user's direction answers, propose a concrete palette:

- 3–5 named colors in OKLCH with their roles (background, text, accent, surface, muted)
- Show the palette visually: generate a simple swatch strip image (horizontal bars or circles, labeled)
- State the color strategy name (Restrained / Committed / Full Palette / Drenched)
- Note any WCAG concerns with proposed combinations

Present and wait for confirmation. The user may adjust individual colors or the overall temperature. Iterate until confirmed.

## Step C: Direction Probes

Generate 2–3 distinct visual direction images. Each probe is a different interpretation of the confirmed brief + palette, not a color variation of the same layout.

Each probe should:

- Show the hero section and at least one content section
- Use the confirmed palette
- Reflect the storytelling arc from the shape brief
- Differ in composition, typography treatment, image handling, or spatial rhythm
- Include a 1–2 sentence label explaining the distinctive move of this direction

Name them clearly: Direction 1, Direction 2, Direction 3.

Present all probes together. Do not pick a favorite; let the user choose.

## Step D: Direction Approval

The user picks one direction, or combines elements from multiple. Possible outcomes:

- **"Direction N"**: proceed with that direction as the visual contract
- **"N but with X from M"**: merge the specified elements, confirm the merged direction in one sentence, proceed
- **"None of these"**: ask what's missing, return to Step C with new probes
- **"Just build"**: the user delegates the choice; pick the strongest probe, state which and why, proceed

The approved direction becomes a binding visual contract for Step 4 (Build). Missing major ingredients from the approved direction in the final build is a blocking defect.

## Step E: Detail Refinement (Optional)

If the user wants to refine before building, generate a closer detail of the approved direction: a specific section, a mobile viewport crop, or a typography/spacing detail. One round maximum; don't loop.

If the user doesn't ask for refinement, skip to Step F.

## Step F: Handoff

Summarize in 3–5 bullets what's locked:

- Approved direction (by number or merged description)
- Palette (final OKLCH values)
- Signature moves committed to
- Any user overrides from Step D/E

State: "Visual direction locked. Building." Then return to craft.md Step 4.
