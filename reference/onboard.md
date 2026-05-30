# Onboard: Design First-Run Flows

"Get users to first value as fast as possible. Onboarding's job is not to teach the product. Its job is to get people to the moment that proves the product is worth their time."

## Assess Onboarding Needs

**Identify the challenge**:
- What are users trying to accomplish?
- What's confusing or unclear about the current experience?
- Where do users get stuck or drop off?
- What's the "aha moment" we want users to reach?

**Understand the users**:
- Experience level (beginners, power users, mixed)?
- Motivation (excited and exploring? required by work?)
- Time commitment (5 minutes? 30 minutes?)
- Alternatives they know (coming from competitor? new to category?)

**Define success**:
- What's the minimum users need to learn to be successful?
- What's the key action? (First project? First invite?)
- How do we know onboarding worked? (Completion rate? Time to value?)

## Onboarding Principles

**Show, Don't Tell**: Demonstrate with working examples. Use real functionality, not separate tutorial mode. Progressive disclosure — teach one thing at a time.

**Make It Optional**: Let experienced users skip. Don't block access to the product. Provide "Skip" or "I'll explore on my own" options.

**Time to Value**: Get to the aha moment ASAP. Front-load the 20% that delivers 80% of value. Save advanced features for contextual discovery.

**Context Over Ceremony**: Teach features when users need them, not upfront. Empty states are onboarding opportunities. Tooltips and hints at point of use.

**Respect User Intelligence**: Don't patronize or over-explain. Be concise. Assume users can figure out standard patterns.

## Onboarding Patterns

### Welcome Screen
- Clear value proposition
- What users will accomplish
- Honest time estimate
- Option to skip (for experienced users)

### Account Setup
- Minimal required information (collect more later)
- Explain why you're asking for each piece
- Smart defaults where possible

### Core Concept Introduction
- Introduce 1–3 core concepts (not everything)
- Simple language, working examples
- Progress indication (step 1 of 3)
- Interactive when possible — do, don't just read

### First Success
- Guide users to accomplish something real
- Pre-populated examples or templates
- Celebrate completion (scaled to moment — don't overdo it)
- Clear next steps

### Empty States

Every empty state needs:
- **What will be here**: Description + screenshot or illustration
- **Why it matters**: The value proposition
- **How to get started**: Clear, single CTA
- **Visual interest**: Illustration or icon — not just text
- **Contextual help**: Optional link to learn more

Empty state types:
- **First use**: Emphasize value, provide template
- **User cleared**: Light touch, easy to recreate
- **No results**: Suggest different query, clear filters option
- **No permissions**: Explain why, how to get access
- **Error state**: What happened, retry option

### Contextual Tooltips
- Appear at relevant moment (first time user sees feature)
- Point directly at relevant UI element
- Brief explanation + benefit
- Dismissable with "Don't show again"
- Optional "Learn more" link

### Guided Tours
Use when: Complex interfaces, significant changes, domain-specific tools.
- Spotlight specific UI elements (dim the rest)
- 3–7 steps max per tour
- Allow users to click freely through tour
- Include "Skip tour" option
- Make replayable (via help menu)
- Interactive over passive (let users click real buttons)
- Focus on workflow, not features ("Create a project" not "This is the project button")

### Progressive Feature Discovery
- Badges or indicators on new/unused features
- Unlock complexity gradually
- Don't show all options immediately

## Implementation

Track onboarding state in `localStorage` ("has seen", "completed step N"). Never show the same tooltip or tour step twice after dismissal. Track completion and drop-off points with analytics.

## Never

- Force users through long onboarding before they can use the product
- Patronize users with obvious explanations
- Show the same tooltip repeatedly (respect dismissals)
- Block all UI during a tour
- Create a separate tutorial mode disconnected from the real product
- Overwhelm with information upfront
- Hide "Skip" or make it hard to find
- Show initial onboarding again to returning users
