# Technical Quality Audit

Run systematic technical quality checks and generate a comprehensive report. Don't fix issues; document them for other commands to address.

This is a code-level audit, not a design critique. Check what's measurable and verifiable in the implementation.

## Diagnostic Scan

Score each of the 5 dimensions 0–4.

### 1. Accessibility (A11y)

Check for:
- **Contrast**: Text contrast < 4.5:1 (or 7:1 for AAA)
- **Missing ARIA**: Interactive elements without proper roles, labels, or states
- **Keyboard navigation**: Missing focus indicators, illogical tab order, keyboard traps
- **Semantic HTML**: Improper heading hierarchy, missing landmarks, divs instead of buttons
- **Alt text**: Missing or poor image descriptions
- **Forms**: Inputs without labels, poor error messaging, missing required indicators

**Score**: 0 = Inaccessible (fails WCAG A) · 1 = Major gaps · 2 = Partial · 3 = Good (WCAG AA mostly met) · 4 = Excellent (WCAG AA fully met, approaches AAA)

### 2. Performance

Check for:
- **Layout thrashing**: Reading/writing layout properties in loops
- **Expensive animations**: Layout-property animation, unbounded blur/filter/shadow, frame drops
- **Missing optimization**: Images without lazy loading, unoptimized assets, missing `will-change`
- **Bundle size**: Unnecessary imports, unused dependencies
- **Render performance**: Unnecessary re-renders, missing memoization

**Score**: 0 = Severe (layout thrash, unoptimized everything) · 1 = Major · 2 = Partial · 3 = Good · 4 = Excellent (fast, lean, well-optimized)

### 3. Theming

Check for:
- **Hard-coded colors**: Colors not using design tokens
- **Broken dark mode**: Missing dark mode variants, poor contrast in dark theme
- **Inconsistent tokens**: Wrong tokens, mixing token types
- **Theme switching**: Values that don't update on theme change

**Score**: 0 = No theming · 1 = Minimal tokens · 2 = Partial · 3 = Good · 4 = Excellent (full token system, dark mode works perfectly)

### 4. Responsive Design

Check for:
- **Fixed widths**: Hard-coded widths that break on mobile
- **Touch targets**: Interactive elements < 44×44px
- **Horizontal scroll**: Content overflow on narrow viewports
- **Text scaling**: Layouts that break when text size increases
- **Missing breakpoints**: No mobile/tablet variants

**Score**: 0 = Desktop-only · 1 = Major issues · 2 = Partial · 3 = Good · 4 = Excellent (fluid, all viewports, proper touch targets)

### 5. Anti-Patterns (CRITICAL)

Check against the absolute bans in the skill. Look for AI slop tells (AI color palette, gradient text, glassmorphism, hero metrics, card grids, generic fonts) and general anti-patterns (gray on color, nested cards, bounce easing, redundant copy).

**Score**: 0 = AI slop gallery (5+ tells) · 1 = Heavy AI aesthetic (3–4 tells) · 2 = Some tells (1–2) · 3 = Mostly clean · 4 = No AI tells

## Generate Report

### Audit Health Score

| # | Dimension | Score | Key Finding |
|---|-----------|-------|-------------|
| 1 | Accessibility | ? | [most critical a11y issue or "--"] |
| 2 | Performance | ? | |
| 3 | Theming | ? | |
| 4 | Responsive Design | ? | |
| 5 | Anti-Patterns | ? | |
| **Total** | | **??/20** | **[Rating band]** |

**Rating bands**: 18–20 Excellent · 14–17 Good · 10–13 Acceptable · 6–9 Poor · 0–5 Critical

### Anti-Patterns Verdict
Start here. Pass/fail: Does this look AI-generated? List specific tells. Be brutally honest.

### Executive Summary
- Audit Health Score: **??/20** ([rating band])
- Total issues found (count by severity: P0/P1/P2/P3)
- Top 3–5 critical issues
- Recommended next steps

### Detailed Findings by Severity

**Severity tags**:
- **P0 Blocking**: Prevents task completion. Fix immediately.
- **P1 Major**: Significant difficulty or WCAG AA violation. Fix before release.
- **P2 Minor**: Annoyance, workaround exists. Fix in next pass.
- **P3 Polish**: Nice-to-fix, no real user impact.

For each issue document:
- **[P?] Issue name**
- **Location**: Component, file, line
- **Category**: Accessibility / Performance / Theming / Responsive / Anti-Pattern
- **Impact**: How it affects users
- **WCAG/Standard**: Which standard it violates (if applicable)
- **Recommendation**: How to fix it
- **Suggested command**: `/impeccable adapt|animate|bolder|clarify|colorize|delight|distill|harden|layout|onboard|optimize|overdrive|polish|quieter|typeset`

### Patterns & Systemic Issues

Identify recurring problems that indicate systemic gaps, not one-off mistakes:
- "Hard-coded colors appear in 15+ components — should use design tokens"
- "Touch targets consistently < 44px throughout mobile"

### Positive Findings

Note what's working well: good practices to maintain and replicate.

## Recommended Actions

List in priority order (P0 first, then P1, P2):

1. **[P?] `/impeccable <command>`**: Brief description (specific context from audit findings)

End with `/impeccable polish` as the final step if any fixes were recommended.

After presenting, tell the user:
> You can ask me to run these one at a time, all at once, or in any order you prefer.
> Re-run `/impeccable audit` after fixes to see your score improve.

**Never**: Report issues without explaining impact · Provide generic recommendations · Skip positive findings · Mark everything P0 · Report false positives without verification.
