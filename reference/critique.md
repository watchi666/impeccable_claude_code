# Critique Workflow

Resolve a single design target, run two independent assessments (design review + detector), synthesize findings, persist a snapshot, and ask the user for improvement priorities.

## Hard Invariants

- Both Assessment A (design review) and Assessment B (detector/browser evidence) are mandatory
- Assessment A completes before detector findings influence synthesis
- Skipped detector = failed critique unless tooling is unavailable
- Viewable targets require browser inspection when possible
- No overlay claims without successful injection

## Setup

**Resolve target** to concrete file path or URL (prefer source over dev URLs).

Read `.impeccable/critique/ignore.md` to drop prior-flagged findings silently.

## Assessment A: Design Review

Evaluate independently before looking at detector output:

- **AI slop check**: Does this look AI-generated? Run the category-reflex test (first-order + second-order) from the skill.
- **Holistic design**: hierarchy, IA, typography, color, accessibility, states, copy
- **Cognitive load**: check against `reference/cognitive-load.md`
- **Emotional journey**: peak-end rule, reassurance timing, where does confidence build or collapse?
- **Nielsen heuristics**: all 10, score 0–4 each — use `reference/heuristics-scoring.md`

Return: AI verdict, heuristic scores, cognitive load findings, emotional journey, 2–3 strengths, 3–5 priority issues, persona red flags (use `reference/personas.md`), minor notes, provocative questions.

## Assessment B: Detector + Browser Evidence

Run isolated from Assessment A — findings don't enter until synthesis.

When browser automation is available:
1. Navigate to target in fresh tab
2. Inject visual overlay script to detect anti-patterns
3. Read console output; note false positives

Return: findings with counts/locations, browser console output, false positives, failed steps with reasons.

## Combined Critique Report

### Design Health Score

Nielsen's 10 heuristics as table — score + key issue per row; total out of 40 with rating band.

| # | Heuristic | Score | Key Issue |
|---|-----------|-------|-----------|
| 1 | System Feedback | ? | |
| … | … | … | … |
| **Total** | | **??/40** | [rating band] |

**Bands**: 36–40 Ship-ready · 28–35 Solid foundation · 20–27 Significant work needed · 12–19 Major overhaul · 0–11 Redesign

### Anti-Patterns Verdict

Start with "Does this look AI-generated?" LLM assessment first, then deterministic scan summary with counts/locations.

### Overall Impression

Brief gut reaction: what works, what doesn't, biggest opportunity.

### What's Working

2–3 specific strengths with reasoning.

### Priority Issues

3–5 problems ordered by impact. Each tagged P0–P3:
- **[P?] What**: Problem name
- **Why it matters**: User/goal impact
- **Fix**: Concrete solution
- **Suggested command**: Applicable `/impeccable` command

### Persona Red Flags

Select 2–3 relevant personas from `reference/personas.md`. Walk through primary action, list specific red flags per persona.

### Minor Observations

Smaller, addressable issues.

### Questions to Consider

Provocative questions unlocking better solutions.

## Snapshot Persistence

After presenting findings, write the report to `.impeccable/critique/<slug>` with metadata (target, total_score, P0/P1 counts). Read trend for last 5 runs and append one line: "**Trend for `<slug>` (last 5 runs): X → Y → Z**".

## Ask the User

After findings, use AskUserQuestion with 2–4 questions tied to actual findings:
1. **Priority direction** — which issue category to tackle first
2. **Design intent** — was tonal mismatch intentional?
3. **Scope** — fix everything or focus on top N?
4. **Constraints** — any sections off-limits?

Skip questions if findings are straightforward (1–2 clear issues); go directly to Recommended Actions.

## Recommended Actions

Post-user-answer summary in priority order:

1. **`/impeccable [command]`**: specific context from critique findings
2. **`/impeccable [command]`**: specific context

Valid commands: adapt, animate, audit, bolder, clarify, colorize, delight, distill, harden, layout, onboard, optimize, overdrive, polish, quieter, shape, typeset.

- Order by user priorities, then impact
- Each description carries enough context to act on
- End with `/impeccable polish` if fixes were recommended

Close with: "Run these one at a time, all at once, or in any order. Re-run `/impeccable critique` after fixes to see your score improve."
