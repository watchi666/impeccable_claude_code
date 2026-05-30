# Overdrive: Push Past Conventional Limits

Context determines what "extraordinary" means. A particle system suits a creative portfolio but not a settings page — though a settings panel with instant optimistic saves and animated state transitions is extraordinary in its own right.

**This command has the highest potential to misfire.** Propose before building.

## Propose Before Building

Think through 2–3 directions with different techniques and aesthetic approaches. Explain trade-offs. Obtain user confirmation before writing any code.

## Assess What "Extraordinary" Means Here

**Visual/marketing surfaces**: Sensory wow — motion sequences, parallax, dimensional effects, atmospheric texture.

**Functional UI**: How it *feels* — instant feedback, smooth state transitions, physics-like interactions, satisfying micro-moments.

**Performance-critical UI**: Invisible but felt — skeleton states that feel native, optimistic updates, zero-jank interactions.

**Data-heavy interfaces**: Fluidity and responsiveness — live-updating charts, smooth filtering, virtualized scrolling that feels infinite.

**The common thread**: Every technique must make the experience genuinely better for users, not just technically impressive.

## The Toolkit

**Cinematic transitions**: View Transitions API for element morphing between states; shared element transitions across pages.

**Scroll-tied animation**: `IntersectionObserver` for trigger points; scroll-driven animations via CSS `animation-timeline: scroll()`.

**Beyond CSS**: WebGL/Canvas for effects CSS cannot express; GSAP for complex coordinated sequences.

**Data feels alive**: Canvas-based charts that animate on data update; smooth interpolation between states.

**Complex property animation**: Clip-path morphing, SVG path animation, filter transitions (blur, brightness, hue-rotate).

**Performance edge**: Virtual scrolling for 10,000+ items; `OffscreenCanvas` for background rendering; Web Workers for heavy computation.

**Device integration**: `DeviceMotionEvent` for tilt/gyro; `matchMedia` for dark mode; `getBattery()` for reduced-effects mode.

## Implement with Discipline

**Progressive enhancement is non-negotiable**: Every technique must degrade gracefully. Test without the enhancement first — if the base experience is broken, fix that first.

**Performance rules**:
- Target 60fps; simplify if dropping below 50fps
- Test on real mid-range devices (not just your M-series Mac)
- Bound expensive effects to small areas (blur, filter, shadow)
- `will-change` only during animation, removed after

**Polish is the difference**: The final 20% — easing curves, timing offsets, secondary motion — distinguishes "cool" from "extraordinary."

**Browser verification is mandatory**: Technically ambitious effects almost never work on the first try. Preview, verify, and iterate.

## Never

- Ignore `prefers-reduced-motion` — provide beautiful static alternatives
- Ship effects causing jank on mid-range devices
- Use bleeding-edge APIs without functional fallbacks
- Add sound without explicit user opt-in
- Use technical ambition to mask weak design fundamentals
- Layer multiple competing "extraordinary" moments — pick one hero effect

## Verify the Result

**Wow test**: Is there a genuine moment of delight or surprise?
**Removal test**: If you removed the effect, would the design be worse?
**Device test**: Does it run smoothly on a mid-range Android phone?
**Accessibility test**: Does it work with `prefers-reduced-motion: reduce`?
**Context test**: Does this level of ambition match the project's personality and goals?
