# Cognitive Load Assessment

Cognitive load is the total mental effort required to use an interface. Overloaded users make mistakes, get frustrated, and leave.

## Three Types of Cognitive Load

### Intrinsic Load: The Task Itself
Complexity inherent to what the user is trying to do. You can't eliminate this, but you can structure it.

**Manage it by**: Breaking complex tasks into discrete steps; providing scaffolding (templates, defaults, examples); progressive disclosure; grouping related decisions together.

### Extraneous Load: Bad Design
Mental effort caused by poor design choices. **Eliminate this ruthlessly.** It's pure waste.

**Common sources**: Confusing navigation; unclear labels that force users to guess; visual clutter; inconsistent patterns; unnecessary steps between user intent and result.

### Germane Load: Learning Effort
Mental effort spent building understanding. This is *good* cognitive load — it leads to mastery.

**Support it by**: Progressive disclosure that reveals complexity gradually; consistent patterns that reward learning; feedback that confirms correct understanding.

## Cognitive Load Checklist

- [ ] **Single focus**: Can the user complete their primary task without distraction?
- [ ] **Chunking**: Information in digestible groups (≤4 items per group)?
- [ ] **Grouping**: Related items visually grouped (proximity, borders, shared background)?
- [ ] **Visual hierarchy**: Immediately clear what's most important?
- [ ] **One thing at a time**: User can focus on a single decision before moving to the next?
- [ ] **Minimal choices**: Decisions simplified (≤4 visible options at any decision point)?
- [ ] **Working memory**: Does the user need to remember info from a previous screen?
- [ ] **Progressive disclosure**: Complexity revealed only when needed?

**Scoring**: 0–1 failures = low (good). 2–3 = moderate (address soon). 4+ = critical fix needed.

## The Working Memory Rule

Humans can hold ≤4 items in working memory at once (Miller's Law revised by Cowan, 2001).

- **≤4 items**: Within working memory limits
- **5–7 items**: Pushing the boundary; consider grouping or progressive disclosure
- **8+ items**: Overloaded; users will skip, misclick, or abandon

**Practical applications**:
- Navigation menus: ≤5 top-level items
- Form sections: ≤4 fields per group before a visual break
- Action buttons: 1 primary, 1–2 secondary, group the rest in a menu
- Dashboard widgets: ≤4 key metrics visible without scrolling
- Pricing tiers: ≤3 options (more causes analysis paralysis)

## Common Violations

**The Wall of Options**: 10+ choices with no hierarchy → group, highlight recommended, use progressive disclosure.

**The Memory Bridge**: User must remember info from step 1 to complete step 3 → keep context visible where it's needed.

**The Hidden Navigation**: User must mentally map where things are → show current location (breadcrumbs, active states, progress indicators).

**The Jargon Barrier**: Technical language forces translation effort → use plain language; define domain terms inline.

**The Visual Noise Floor**: Every element has the same weight → establish clear hierarchy: one primary, 2–3 secondary, rest muted.

**The Inconsistent Pattern**: Similar actions work differently in different places → standardize. Same type of action = same type of UI.

**The Multi-Task Demand**: Interface requires processing multiple simultaneous inputs → sequence the steps.

**The Context Switch**: User must jump between screens to gather info for a single decision → co-locate information needed for each decision.
