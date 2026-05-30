# Extract Flow: Design System Consolidation

Identify and consolidate reusable UI patterns into a design system.

## Key Process Steps

1. **Discovery & Planning**: Locate existing design system infrastructure. If no design system exists, STOP and clarify with the user before creating one.

2. **Pattern Identification**: Focus on UI elements appearing 3+ times with consistent intent — repeated components, hard-coded values, composition patterns.

3. **Extraction Planning**: Document which components to extract, design tokens to create, necessary naming conventions.

4. **Implementation**: Build enhanced reusable versions with proper APIs, variants, accessibility features, documentation.

5. **Migration & Testing**: Systematically replace existing implementations with shared versions while maintaining visual and functional parity.

6. **Documentation**: Update design system records with new components, tokens, examples, and usage guidelines.

## Critical Principles

"Premature abstraction is worse than duplication." Don't create overly generic components or extract context-specific implementations without proper generalization.

Prioritize incremental growth — extract demonstrably reusable patterns rather than speculative future-use cases.
