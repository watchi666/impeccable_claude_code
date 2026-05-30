# Shape: Design Brief Before Implementation

"Most AI-generated UIs fail not because of bad code, but because of skipped thinking."

This command structures design thinking before implementation. It produces a design brief through discovery conversation — not guesswork — ensuring implementation precision.

## Phase 1: Discovery Interview

A required structured conversation (not optional). Ask 2–3 questions per round, then stop. One round is typical; add a second only for material gaps. Use "assert-then-confirm" over open menus when answers are already clear.

Cover:

**Purpose & Context**: What problem does the feature solve? Who uses it, and when?

**Content & Data**: What displays or collects? What are realistic ranges and edge cases?

**Design Direction**: 
- Color strategy (Restrained / Committed / Full palette / Drenched)
- Theme: write the physical scene sentence — who, where, ambient light, mood — until it forces the dark/light answer
- 2–3 named anchor references (specific brands, interfaces, or aesthetics)

**Scope**: Fidelity level, breadth, interactivity, time intent.

**Constraints**: Technical, content, mobile/responsive, accessibility needs.

**Anti-Goals**: What shouldn't this be? What's the biggest risk?

If PRODUCT.md and DESIGN.md exist, use them to reduce repetition — but they answer project-level questions, not this task's specific direction.

## Phase 1.5: Visual Direction Probes (Harness-Gated)

When conditions align — net-new work, mid-fi or higher fidelity, native image generation available — generate **2–4 distinct direction probes** to pressure-test the brief before finalizing.

If image generation is unavailable: state this in one line and proceed directly to Phase 2.

## Phase 2: Design Brief

Present the brief in one of two forms:

**Compact** (3–5 bullets): For tasks where scope, content, and visual direction are already clear. End with "confirm or override."

**Full structured brief**: For genuinely ambiguous, multi-screen, or stakeholder-heavy tasks.

Brief structure:
1. Feature Summary
2. Primary User Action
3. Design Direction (color strategy, scene sentence, anchor references)
4. Scope
5. Layout Strategy
6. Key States
7. Interaction Model
8. Content Requirements
9. Recommended References (which `reference/*.md` files to load for craft)
10. Open Questions

## Critical Discipline

**Do not present a brief and then continue to code in the same response, even if the brief feels obvious.** The user's confirmation is the gate.

The pause between shape and implementation is intentional — it separates thinking from building.
