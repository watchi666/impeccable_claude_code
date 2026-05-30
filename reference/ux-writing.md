# UX Writing

Practical standards for user-facing copy across digital interfaces.

## Core Rules

### Button Labels

Specific verb+object combinations, not generic terms:
- "Save changes" not "OK"
- "Create account" not "Submit"
- "Delete 5 items" not "Delete selected" (for destructive actions — be explicit)

### Error Messages

Three-part formula: what happened → why → how to fix.

"Email address isn't valid. Please include an @ symbol." — not "Invalid input."

Never blame the user. Never use exclamation marks in error states.

### Empty States

Onboarding opportunities, not dead ends. Acknowledge the void → explain value → prompt action.

"No projects yet. Create your first project to get started." + CTA button.

### Confirmation Dialogs

Use sparingly. Prefer undo functionality — it's a superior user experience for most actions. When dialogs are necessary: state the specific action and consequences clearly.

## Voice & Tone

**Voice** is your consistent brand personality. **Tone** adapts to context.

Error moments require empathetic, helpful language — never humor. Frustrated users need solutions, not jokes.

## Accessibility

- Standalone link text: "View pricing plans" not "click here"
- Icon buttons require `aria-label` attributes for screen readers
- Alt text describes content and function, not appearance

## Terminology Consistency

Select one term per concept and enforce it across the entire product. Don't mix "workspace" / "project" / "space" for the same thing.

## Internationalization

German text expands ~30% beyond English — allocate space deliberately. Avoid idioms, cultural references, and wordplay that won't translate. Use Unicode-aware string handling.

## Practical Checklist

- [ ] Every button label starts with a verb
- [ ] Every error message says what to do next
- [ ] No placeholder text as the only label
- [ ] Links are descriptive out of context
- [ ] Consistent terminology throughout
- [ ] No jargon without inline definition
- [ ] Destructive actions are explicit about consequences
