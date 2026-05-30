# Adapt: Design for Different Contexts

"Adaptation is rethinking the experience for the new context, not scaling pixels."

The trap is treating adaptation as scaling. Understand three dimensions before adapting: original design assumptions, target platform constraints, and specific adaptation challenges.

## Assess Adaptation Challenge

**Source context**: Original design assumptions (screen size, input method, connection speed, usage scenario).

**Target context**: Device type, input method, screen constraints, usage patterns, user expectations.

**Adaptation challenges**: What won't fit, won't work, or feels inappropriate in the new environment?

## Platform-Specific Strategies

### Mobile Adaptation (Desktop → Mobile)

**Layout**: Single-column, vertical stacking. No sidebars. Content first.

**Interaction**: 44×44px minimum touch targets. No hover-dependent functionality. Thumb-zone placement for primary actions (bottom of screen, reachable with one hand).

**Content**: Progressive disclosure — show less, reveal on demand. Compress navigation.

**Navigation**: Tab bar or hamburger; never expose a full nav menu.

### Tablet Adaptation (Hybrid)

Two-column layouts adapting between portrait/landscape orientations. Support both touch and pointer input. Consider split-view patterns for master-detail content.

### Desktop Adaptation (Mobile → Desktop)

Multi-column layouts leveraging available width. Hover states, keyboard shortcuts, right-click context menus. Expand progressive disclosure — more can be visible simultaneously.

### Print Adaptation (Screen → Print)

- Black-and-white layout; test without color
- Plan page breaks to avoid splitting mid-content
- Expand content: full URLs visible (not hyperlinked text)
- Remove interactive elements and navigation
- Use `@media print` CSS

### Email Adaptation (Web → Email)

- Max width 600px
- Table-based layouts (CSS Grid and Flexbox not universally supported)
- Inline styles (external stylesheets often stripped)
- Single-column for mobile safety
- Test in multiple email clients (Outlook is the IE of email)

## Implement Adaptations

**Breakpoints**: Content-driven, not device-driven. Start narrow, stretch until design breaks, add breakpoint there. Three standard breakpoints (640, 768, 1024px) typically suffice.

**Input method detection** (more reliable than screen size for interaction patterns):
```css
@media (pointer: coarse) { /* touch */ }
@media (hover: none) { /* no hover */ }
```

**Touch targets**: Small visual elements still need 44px minimum hit areas — use padding or pseudo-elements.

**Notched devices**: `env(safe-area-inset-*)` with `viewport-fit=cover`.

## Verify Adaptations

Test on real devices — not just DevTools. Emulation misses actual touch interactions, real CPU/memory constraints, and network latency. Test:
- Multiple screen sizes AND orientations
- Touch vs. pointer input
- Multiple browsers
- Different OS (text rendering differs)
- Slow network conditions
- Keyboard-only navigation on every platform
