# Persona-Based Design Testing

Evaluate interfaces through five distinct user archetypes, each exposing different failure modes.

## The Five Personas

### Alex — Impatient Power User
Prioritizes efficiency and shortcuts. Abandons products with unnecessary steps or slow animations.

**Red flags**: Forced onboarding, no keyboard shortcuts, redundant confirmation dialogs, sluggish transitions.

### Jordan — Confused First-Timer
Needs explicit guidance and clear labels. Abandons interfaces that assume prior knowledge.

**Red flags**: Jargon, unlabeled icons, no empty-state guidance, unclear next steps.

### Sam — Accessibility-Dependent User
Requires keyboard navigation, proper ARIA labels, and WCAG AA color contrast (minimum 4.5:1).

**Red flags**: Missing focus indicators, color-only information, non-semantic HTML, broken tab order.

### Riley — Deliberate Stress Tester
Methodically explores edge cases and unexpected inputs to identify silent failures and state management issues.

**Red flags**: No error states, silent failures, broken states after back navigation, data loss on refresh.

### Casey — Distracted Mobile User
Works one-handed on phones, needs thumb-zone actions, and requires state preservation across interruptions.

**Red flags**: Small touch targets, important actions in top corners, no state persistence, hover-dependent interactions.

## Persona Selection by Interface Type

| Interface Type | Recommended Personas |
|----------------|---------------------|
| Checkout/payment flow | Casey, Riley, Jordan |
| Dashboard / data table | Alex, Sam |
| Onboarding / signup | Jordan, Casey |
| Settings / configuration | Alex, Riley |
| Public marketing page | Jordan, Sam |
| Complex form / wizard | Riley, Jordan, Sam |

## Custom Personas

When a PRODUCT.md or Design Context section exists, derive 1–2 additional personas from project-specific audience data. Testing grounded in actual user characteristics beats speculation.

## How to Use

Walk through the interface as each relevant persona. For each step, ask: Would this persona succeed here? What would frustrate or block them? Document specific friction points — not general impressions — and tag findings with the persona name for the critique report.
