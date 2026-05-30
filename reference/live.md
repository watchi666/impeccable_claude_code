# Impeccable Live Mode

Interactive design variant generation via AI-assisted workflow in the browser.

## Core Workflow

1. **Initialization**: Boot the helper server via `live.mjs`
2. **Navigation**: Open the app URL (never use the helper's port directly)
3. **Polling loop**: Execute `live-poll.mjs` repeatedly to handle events
4. **Event handling**: Respond to generation, steering, accept/discard requests
5. **Cleanup**: Stop server and remove injection tags

## Key Constraints

- No skipped steps — execute the contract in exact order
- Long polling: never use short timeouts (default 600,000ms)
- One edit per generation: write all three variants in a single file modification
- Preserve existing visual identity before planning variations
- Expose 2–3 tunable axes per variant based on composition size

## Design Generation Process

When handling a `generate` event:
1. Read annotations if screenshot exists
2. Wrap the element using the deterministic helper
3. Extract identity from CSS variables, computed styles, and siblings
4. Plan three variants along different primary axes (hierarchy, layout, typography, color, density, structure)
5. Write complete HTML replacements with scoped CSS in one edit
6. Declare parameters as JSON metadata on variant wrappers

## Parameter Strategy by Visual Weight

- Leaf elements: 0 parameters
- Small compositions: 0–1 parameters
- Medium compositions: target 2 parameters
- Large compositions: 2–3 parameters (4 max)

## Configuration

First-time setup requires `.impeccable/live/config.json` with file targets, CSP patches, and syntax detection.
