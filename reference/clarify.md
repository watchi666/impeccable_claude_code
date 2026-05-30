# Clarify: Improve UX Copy

"Vague copy creates support tickets and abandonment; specific copy gets users through the task."

"Good UX writing is invisible. Users should understand immediately without noticing the words."

## Assess Current Copy

**Find clarity problems**:
- Jargon (unexplained technical terms)
- Ambiguity (multiple possible interpretations)
- Passive voice constructions
- Excessive length or terseness
- Unstated user assumptions
- Missing contextual information
- Mismatched tone (humor during errors, formality in casual product)

**Understand context**: What's the user trying to do? What emotional state are they in? What's the consequence of misunderstanding?

## Improve Copy Systematically

### Error Messages

Three-part formula: what happened → why → how to fix.

- "Email address isn't valid. Please include an @ symbol." ✓
- "Invalid input." ✗

Never blame the user. Never use exclamation marks in error states. Never use humor — frustrated users need solutions.

Differentiate by error type:
- Validation: "Password must be at least 8 characters."
- Network: "Couldn't save your changes. Check your connection and try again."
- Permission: "You don't have access to this. Ask your admin to invite you."

### Form Labels & Instructions

- Always use visible `<label>` elements — placeholders disappear on input
- Show format examples upfront: "Date (MM/DD/YYYY)"
- Mark required vs. optional clearly — prefer marking optional over required
- Validate on blur (after leaving field), not on keystroke

### Button & CTA Text

Specific verb+object, not generic terms:
- "Save changes" not "OK"
- "Create account" not "Submit"
- "Delete 5 items" not "Delete selected" (be explicit about consequences)
- "Send message" not "Go"

### Help Text & Tooltips

- Appear only when helpful, not everywhere
- Brief explanation + benefit (not just restatement of the label)
- Dismissable; "Don't show again" for persistent tooltips

### Empty States

Onboarding opportunities — not dead ends:
1. What will be here (description + illustration)
2. Why it matters (value proposition)
3. How to get started (single, clear CTA)

### Success Messages

Confirm what happened specifically: "Message sent to Alex." not "Success!" Calibrate celebration to the action's importance.

### Loading States

Write product-specific messages, not generic filler. "Finding your recent files..." not "Loading..." Not "Herding pixels" or other clichéd placeholders.

### Confirmation Dialogs

Use sparingly — prefer undo. When necessary:
- State the specific action and consequences
- Use explicit, irreversible-sounding language for destructive actions: "Delete project" not "Remove"
- Provide both options: destructive action + cancel

### Navigation & Wayfinding

- Link text must be meaningful out of context: "View pricing plans" not "click here"
- Breadcrumbs and page titles should match
- Active states must be visually unambiguous

## Apply Clarity Principles

1. **Be specific**: Avoid generic placeholders
2. **Be concise**: Eliminate unnecessary words
3. **Be active**: "Save your work" not "Your work will be saved"
4. **Be human**: Conversational tone appropriate to context
5. **Tell users what to do** (not just outcomes)
6. **Consistent terminology**: Pick one term per concept and enforce it everywhere

## Never

- Use unexplained jargon
- Blame users for errors
- Be vague when specificity is possible
- Use humor during errors or destructive actions
- Vary terminology for the same concept
- Repeat information the user already knows
- Rely solely on placeholder text as labels
- Use "Oops!" as an error message (lazy and patronizing)

## Verify Improvements

- **Comprehension**: Can users understand without external context?
- **Actionability**: Do users know exactly what to do next?
- **Brevity**: Is every word earning its place?
- **Consistency**: Same concept, same term, everywhere?
- **Tone**: Appropriate to the emotional moment?
