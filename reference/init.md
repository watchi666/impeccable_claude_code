# Init Flow

Setup command that establishes project context through three core artifacts:

1. **PRODUCT.md** — Strategic foundation: register (brand vs. product), users, purpose, personality, anti-references, design principles, accessibility.
2. **DESIGN.md** — Visual system: theme, colors, typography, components, layout (Google Stitch standards).
3. **Live Mode Config** — Pre-configured `.impeccable/live/config.json` for variant generation.

## Core Process

**Step 1**: Load existing files.
**Step 2**: Perform a single thorough codebase crawl to feed all downstream work.
**Step 3**: Structured interview (2–3 questions per round) to confirm register and strategic direction.
**Step 4**: Synthesize answers into PRODUCT.md after user confirmation.
**Step 5**: Offer `/impeccable document` to generate or update DESIGN.md.
**Step 6**: Pre-configure live mode if code exists, including CSP detection.
**Step 7**: Recommend next commands tailored to what the crawl discovered.

## Key Principle

Never silently overwrite an existing file. Always confirm first. If both PRODUCT.md and DESIGN.md exist, halt to ask which (if any) to refresh.
