# Animate: Add Purposeful Motion

"Add motion that conveys state, gives feedback, and clarifies hierarchy. Cut motion that exists only for decoration."

Animation fatigue is a real cost; spend the budget on the moments that need it. One well-orchestrated experience beats scattered animations everywhere.

## Register

**Brand**: Motion is part of the voice. One well-rehearsed entrance beats scattered micro-interactions. Staggered reveals, scroll-triggered sequences, atmospheric effects.

**Product**: Motion conveys state — feedback, reveal, loading, transitions between views. Nothing purely decorative. 150–250ms for most transitions.

## Assess Animation Opportunities

Identify static pain points:
- Missing feedback (actions without visual acknowledgment)
- Jarring transitions (instant state changes)
- Unclear relationships (spatial or hierarchical confusion)
- Lack of delight (functional but joyless)
- Missed guidance (directing attention or explaining behavior)

Understand context before planning:
- Personality (playful vs. serious, energetic vs. calm)
- Performance budget (mobile-first? complex page?)
- Audience (motion-sensitive? power users?)
- Priority (hero animation vs. many micro-interactions?)

## Plan Animation Strategy

- **Hero moment**: one signature animation (brand only, or key product milestone)
- **Feedback layer**: acknowledgment of every user action
- **Transition layer**: smoothing state changes
- **Delight layer**: surprise and delight at key moments

## Implement Animations

### Entrance Animations
- Page load choreography (staggered reveals, 50–100ms delays)
- Hero section (dramatic entrance for brand)
- Content reveals (scroll-triggered via Intersection Observer)
- Modal/drawer entry (slide + fade)

### Micro-interactions
- Button feedback (hover, click, loading states)
- Form interactions (focus, validation)
- Toggle switches (smooth slide + color transition)
- Checkboxes/radio (check mark, ripple)
- Like/favorite (scale + rotation, particles)

### State Transitions
- Show/hide (fade + slide)
- Expand/collapse (height: `grid-template-rows`, not `height`)
- Loading states (skeleton, spinner, progress)
- Success/error (color transitions, icons)
- Enable/disable (opacity, cursor)

### Navigation & Flow
- Page transitions (crossfade, shared elements)
- Tab switching (slide indicator, content fade)
- Carousel/slider (smooth transforms, snap points)
- Scroll effects (parallax, sticky headers, progress)

### Delight Moments
- Empty states (floating illustrations)
- Completed actions (confetti, flourish)
- Contextual animation (time-of-day themes, easter eggs)

## Technical Implementation

### Timing

| Duration | Use |
|----------|-----|
| 100–150ms | Instant feedback (button press, toggle) |
| 200–300ms | State changes (menus, tooltips) |
| 300–500ms | Layout changes (accordions, modals) |
| 500–800ms | Entrance animations |

Exit animations: ~75% of enter duration.

### Easing Curves

```css
--ease-out-quart: cubic-bezier(0.25, 1, 0.5, 1);   /* Smooth */
--ease-out-quint: cubic-bezier(0.22, 1, 0.36, 1);  /* Snappier */
--ease-out-expo:  cubic-bezier(0.16, 1, 0.3, 1);   /* Decisive */
```

No bounce, no elastic — they feel dated.

### CSS Animations
- Transitions for state changes
- `@keyframes` for complex sequences
- `transform` and `opacity` for reliable movement
- Blur, filters, masks, shadows for atmospheric effects (bound to small areas)

### JavaScript Animation
- Web Animations API for programmatic control
- Framer Motion for React
- GSAP for complex sequences

### Performance
- Prefer `transform`/`opacity` — compositor-only, no layout
- Avoid animating `width`, `height`, `top`, `left`, `padding`, `margin`
- Add `will-change` sparingly and only during animation
- Monitor 60fps on real mid-range devices

### Accessibility

```css
@media (prefers-reduced-motion: reduce) {
  * {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
}
```

## Never

- Use bounce or elastic easing
- Animate layout properties casually
- Use durations over 500ms for feedback
- Animate without purpose
- Ignore `prefers-reduced-motion`
- Animate everything
- Block interaction during animations

## Verify Quality

- Smooth at 60fps on target devices
- Feels natural (not mechanical or floaty)
- Appropriate timing (not too fast or too slow)
- Reduced motion works correctly
- Doesn't block interaction
- Adds value — not just movement
