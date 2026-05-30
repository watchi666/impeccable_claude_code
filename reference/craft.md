# Craft Flow

Build a feature with impeccable UX and UI quality: shape the design, land the visual direction, build real production code, inspect and improve in-browser until it meets a high-end studio bar.

Before writing code, you need: PRODUCT.md loaded, register identified and the matching reference loaded, and a confirmed design direction for this task (either from `shape` or supplied by the user). PRODUCT.md is project context, not a task-specific brief.

Treat any approved visual direction (generated mock or stated reference) as a concrete contract for composition, hierarchy, density, atmosphere, signature motifs, and distinctive visual moves. Don't let mocks replace structure, copy, accessibility, or state design. But if the live result lacks the approved direction's major ingredients, the implementation is wrong.

### Gates: do not compress

Craft has **multiple user gates**, not one. When the harness has native image generation, the gate sequence before code is:

1. **Shape brief confirmed** (Step 1)
2. **Direction questions answered** (codex.md Step A)
3. **Palette confirmed** (codex.md Step B)
4. **One mock direction approved or delegated** (codex.md Step D)

Stop at every gate. **Shape confirmation alone is NOT a green light to start coding.** It is the green light to begin the direction questions. Compressing gates 2 through 4 because the shape brief felt complete is the dominant failure mode of this flow.

When the harness lacks native image generation, gates 2–4 collapse into the brief itself, and shape confirmation advances straight to code.

## Step 0: Project Foundation

Before shape, before code: figure out what kind of project you're working in.

Check for:
- An existing framework: `astro.config.mjs/ts`, `next.config.js/ts`, `nuxt.config.ts`, `svelte.config.js`, `vite.config.js/ts`, `package.json` with framework deps. **If found, use it.** Do not introduce a second framework. Do not write to `dist/` or `build/` directly.
- An existing component library or design system: `src/components/`, `app/components/`, a `tokens.css` / `theme.ts`. Read what's there before adding to it.
- An existing icon set: `lucide-react`, `@phosphor-icons/react`, `@iconify/*`, hand-rolled SVG sprites. **Use what's already in the project**; don't introduce a second set.

If the directory is empty (greenfield), ask the user what to build on, with sensible defaults framed by the brief:
- Astro — for content-led brand sites, landing pages, marketing surfaces
- SvelteKit / Next.js / Nuxt — when the brief implies an app surface or significant interactivity
- Single index.html — one-shot demo, prototype, or deliberately framework-free experiment

Default: Astro for brand briefs, the project's existing framework for product briefs. Ask once; don't re-ask mid-task.

## Step 1: Shape the Design

Run `/impeccable shape`, passing along whatever feature description the user provided. Shape is **required** for craft — it produces a confirmed direction.

Present the shape output and stop. Wait for the user to confirm, override, or course-correct before writing code.

If the user already supplied a confirmed brief or ran shape separately, use it and skip this step.

When the original prompt + PRODUCT.md already answer scope, content, and visual direction with no real ambiguity, the shape output can be **compact** (3–5 bullets stating what you're building and the visual lane, ending with one or two specific questions or "confirm or override"). The full structured brief is reserved for genuinely ambiguous, multi-screen, or stakeholder-heavy tasks. Don't pad a clear brief into a long one to look thorough; equally, don't skip the pause to look efficient.

## Step 2: Load References

Based on the design brief's "Recommended References" section, consult the relevant reference files. At minimum, always consult:

- `spatial-design.md` for layout and spacing
- `typography.md` for type hierarchy

Then add based on the brief's needs:
- Complex interactions or forms? → `interaction-design.md`
- Animation or transitions? → `motion-design.md`
- Color-heavy or themed? → `color-and-contrast.md`
- Responsive requirements? → `responsive-design.md`
- Heavy on copy, labels, or errors? → `ux-writing.md`

## Step 3: Visual Direction (Optional, Harness-Gated)

If the harness has native image generation, this step is mandatory — load `codex.md` and follow Steps A–F before returning here for Step 4.

If the harness lacks native image generation, state in one line that the visual-direction-by-generation step is being skipped because the harness lacks native image generation, then proceed. The one-line announcement is required — it forces a conscious decision instead of letting the step quietly evaporate.

Whether you generated mocks or not: don't replace required imagery with generic cards, bullets, emoji, fake metrics, or filler copy. Image-led briefs (restaurants, hotels, magazines, photography, food, travel, fashion) need real or sourced imagery, not CSS scenery.

## Step 4: Build to Production Quality

**Precondition**: if Step 3 used native image generation, Steps A–D in `codex.md` must be complete before any code — questions answered, palette confirmed, mocks generated, one direction approved or delegated. Do not mention implementation or file paths until that's done.

Implement the feature in passes so structure, visual system, states, motion/media, and responsive behavior each get deliberate attention.

### Production bar (definition of done)

- **Real content.** No placeholder copy, images, dead links, fake controls, or unused scaffold at presentation time.
- **Preserve the approved mock's major ingredients.** Missing hero objects, imagery, section structure, CTA/nav treatment, or distinctive motifs are blocking defects unless the user accepted the change.
- **Semantic first.** Real headings, landmarks, labels, form associations, button/link semantics, accessible names, state announcements where needed.
- **Deliberate spacing and alignment.** No default gaps, arbitrary margins, unbalanced whitespace, or accidental optical misalignment.
- **Intentional typography.** Chosen loading strategy, clear hierarchy, readable measure, stable line breaks, no overflow at any width.
- **Realistic state coverage.** Default, hover, focus-visible, active, disabled, loading, error, success, empty, overflow, long/short text, first-run.
- **Finished interaction quality.** Keyboard paths, touch targets, feedback timing, scroll behavior, state transitions, no hover-only functionality.
- **Coherent icon set.** Use the project's established set; otherwise pick one library. Don't mix.
- **Respect the build pipeline.** Edit source files and run the project's build (`npm run build` or equivalent). Don't write to `build/` / `dist/` / `.next/` directly — that skips asset hashing, image optimization, and CSS extraction.
- **Verify image URLs before referencing them.** Without verification, prefer fewer images you're confident about over guessed photo IDs that ship as broken placeholders.
- **Optimized imagery and media.** Correct dimensions, useful alt text, lazy loading below the fold, modern formats when practical, responsive `srcset`/`picture` for raster.
- **Premium motion.** Atmospheric blur, filter, mask, shadow, reveal when they improve the experience. No casual layout-property animation. Respect reduced motion. Avoid choreography that blocks task completion.
- **Maintainable.** Reusable local patterns, clear component boundaries, project conventions. No one-off hacks when a local pattern exists.
- **Technically clean.** Production build passes, no console errors, no avoidable layout shift, no needless dependencies, no broken asset paths.
- **Ask when uncertain.** If a discovery materially changes the brief or approved direction, stop and ask. Don't guess.

## Step 5: Iterate Visually

Look at what you built like a designer would. Use whatever the harness gives you (connected browser, screenshotting tool, Playwright, or asking the user) for responsive testing (mobile, tablet, desktop minimum) and general visual validation.

For long-form brand surfaces, inspect major sections individually. Thumbnails hide spacing, clipping, and cascade defects.

After the first pass, write an honest critique against the brief and impeccable's DON'Ts. Patch material defects and re-inspect. **Don't invent defects to demonstrate iteration.** A confident "first pass clean, shipping" beats a fake fix.

Actively check: responsive behavior, every state (empty / error / loading / edge), craft details (spacing, alignment, hierarchy, contrast, motion timing, focus), performance basics.

Exit bar: defensible in a high-end studio review.

## Step 6: Present

- Show the feature in its primary state
- Summarize the viewports checked and most important fixes made after inspection
- Walk through the key states (empty, error, responsive)
- Explain design decisions that connect back to the design brief
- Note any remaining limitations or follow-up risks honestly
- Ask: "What's working? What isn't?"
