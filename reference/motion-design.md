# Motion Design

Practical standards for UI animation timing and easing. Thoughtful timing and material selection matter more than animation quantity.

## Timing

| Duration | Use |
|----------|-----|
| 100–150ms | Instant feedback (button presses, toggles) |
| 200–300ms | State changes (menus, tooltips) |
| 300–500ms | Layout shifts (accordions, modals) |
| 500–800ms | Entrance effects (page loads) |

**Exit animations are faster than entrances.** Use ~75% of enter duration for exits.

## Easing Curves

Avoid the generic `ease` function. Use specific curves:
- **Ease-out** for entering elements (decelerates into place)
- **Ease-in** for departing elements (accelerates away)
- **Exponential curves** (Quart, Quint, Expo) for natural motion that mimics physics

Avoid bounce and elastic effects — they feel dated.

Recommended: `cubic-bezier(0.25, 1, 0.5, 1)` for smooth deceleration.

## Animation Materials Beyond Transform/Opacity

Premium interfaces leverage:
- **Blur / backdrop-filter**: Depth and layering
- **Clip paths**: Reveal and conceal
- **Masks**: Directional wipes
- **Shadow animation**: Elevation changes

Only use when they enhance smoothness and don't tax performance on target devices.

## Accessibility

Vestibular disorders affect ~35% of adults over 40. `prefers-reduced-motion` is essential, not optional:

```css
@media (prefers-reduced-motion: reduce) {
  * { animation-duration: 0.01ms !important; transition-duration: 0.01ms !important; }
}
```

## Perceived Performance

Leverage skeleton screens and progressive content loading rather than relying solely on animation speed. The goal is to feel fast, not just be fast.

## Core Principle

Add motion that conveys state, gives feedback, and clarifies hierarchy. Cut motion that exists only for decoration.
