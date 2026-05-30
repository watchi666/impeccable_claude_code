# Teach Flow: Design Context Setup

Structured interview process that gathers strategic and visual design context for projects. Produces two foundational files:

1. **PRODUCT.md** — Strategic answers (who/what/why): register, users, purpose, brand personality, anti-references, design principles, accessibility
2. **DESIGN.md** — Visual answers (how it looks): colors, typography, components, layout

## Process (6 Steps)

**Step 1: Load State**

Check which files already exist and follow the decision tree:
- Neither file → do Steps 2–4, then decide on DESIGN.md
- PRODUCT.md exists, DESIGN.md missing → skip to Step 5
- Both exist → ask user which to refresh
- Just DESIGN.md → create PRODUCT.md first

**Never silently overwrite existing files.**

**Step 2: Explore Codebase**

Scan README, package.json, components, brand assets, design tokens, style guides. Form a "register hypothesis" (brand vs. product). Note what you've learned and what remains unclear.

**Step 3: Ask Strategic Questions**

Use interview mode, not confirmation mode. Ask 2–3 questions per round and **wait for answers**. Cover: register, users/purpose, brand personality, anti-references, accessibility.

At least one real user-answer round is required before drafting PRODUCT.md.

**Step 4: Write PRODUCT.md**

Only after user confirms strategic answers. Structure:
- Register (brand or product)
- Users
- Product Purpose
- Brand Personality
- Anti-references
- Design Principles (3–5 strategic rules, not visual ones)
- Accessibility & Inclusion

**Step 5: Decide on DESIGN.md**

Offer `/impeccable document`. If code exists, capture the visual system. If pre-implementation, seed starter answers. User can re-run later.

**Step 6: Wrap Up & Refresh Context**

Summarize what was written and the guiding principles. Re-run the loader so subsequent commands use fresh PRODUCT.md. Resume any blocked impeccable command (e.g., `/impeccable craft`) with the loaded context.

## Key Principle

Never synthesize PRODUCT.md from the task prompt alone. Interview first, confirm answers, then write.
