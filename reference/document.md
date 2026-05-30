# DESIGN.md Generation Reference

Creates a `DESIGN.md` file capturing a project's visual design system, enabling AI agents to generate on-brand screens.

## Core Structure

1. **YAML frontmatter**: Machine-readable design tokens (colors, typography, rounded corners, spacing, components)
2. **Markdown body**: Exactly six sections in fixed order: Overview, Colors, Typography, Elevation, Components, Do's and Don'ts

## Token Schema Rules

- **Color format**: Hex sRGB only (`#RGB`, `#RRGGBB`)
- **Token references**: Use `{path.to.token}` syntax (e.g., `{colors.primary}`)
- **Component properties**: Limited to 8 props — `backgroundColor`, `textColor`, `typography`, `rounded`, `padding`, `size`, `height`, `width`

## Two Workflows

**Scan Mode** (default): Extract tokens from existing code, auto-build frontmatter, write full DESIGN.md.

**Seed Mode**: For pre-implementation projects. Conduct a five-question interview, produce minimal scaffold marked `<!-- SEED -->`.

## Scan Mode Steps

1. Search for tokens in CSS custom properties, Tailwind config, CSS-in-JS theme files
2. Auto-extract and organize: Group colors by role (Primary / Secondary / Tertiary / Neutral)
3. Solicit creative input: North Star metaphor, overview voice, color descriptive names
4. Write DESIGN.md with frontmatter and six markdown sections
5. Write `.impeccable/design.json` sidecar for extended data
6. Confirm with user

## Do's and Don'ts Guidelines

- Be forceful: "Prohibited", "forbidden", "never", "always" — not "consider" or "prefer"
- Cite anti-references by name in Don'ts
- Provide concrete audit tests with exact values in parentheses

## Critical Constraints

- Never reorder or rename the six sections
- Don't duplicate token values across frontmatter and prose
- Don't overwrite existing DESIGN.md silently — ask the user first
