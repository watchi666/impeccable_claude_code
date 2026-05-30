# Interaction Design

## The Eight Interactive States

Every interactive element needs all eight states designed:

| State | Visual Treatment |
|-------|-----------------|
| Default | Base styling |
| Hover | Subtle lift, color shift |
| Focus | Visible focus ring |
| Active | Pressed in, darker |
| Disabled | Reduced opacity, no-pointer cursor |
| Loading | Spinner or skeleton |
| Error | Red border, icon, message |
| Success | Green check, confirmation |

**The common miss**: Designing hover without focus, or vice versa. Keyboard users never see hover states — they must be designed separately.

## Focus Rings: Do Them Right

**Never `outline: none` without a replacement.** It's an accessibility violation.

Use `:focus-visible` to show focus rings only for keyboard navigation (not on mouse click):

```css
:focus-visible {
  outline: 2px solid var(--color-focus);
  outline-offset: 2px;
}
```

Focus ring requirements:
- High contrast (3:1 minimum against adjacent colors)
- 2–3px thick
- Offset from element (not inside it)
- Consistent across all interactive elements

## Form Design: The Non-Obvious

- Always use explicit `<label>` elements — placeholders disappear on input
- Validate on blur (after leaving the field), not on keystroke
- Error messages below the field with ARIA association (`aria-describedby`)
- Mark optional fields, not required — it's a shorter list

**Optimistic updates**: Show success immediately, roll back on failure. Appropriate for low-stakes actions (likes, follows). Never for payments or destructive operations.

## Loading States

**Skeleton screens > spinners**: They preview content shape and feel faster than generic spinners.

Use contextual loading states:
- Inline skeleton for content areas
- Button spinner for form submissions (disable the button too)
- Full-page skeleton only for initial page load
- Never block the entire interface for partial loads

## Modals: The Inert Approach

Focus trapping is now simple using native `<dialog>` and the `inert` attribute:

```html
<dialog id="modal">
  <!-- content -->
</dialog>
```

The `inert` attribute on background content prevents focus from escaping. Native `<dialog>` handles focus management, ESC key, and backdrop click.

## The Popover API

```html
<button popovertarget="tip">Help</button>
<div id="tip" popover>Helpful content</div>
```

Built-in benefits: light-dismiss (click outside closes), proper stacking, no z-index wars, accessible by default. Elements render in the top layer — above all other content.

## Dropdown & Overlay Positioning

**The #1 dropdown bug**: `position: absolute` inside a container with `overflow: hidden` or `overflow: auto` clips the dropdown. Solution: use `position: fixed`, the Popover API (top layer), or a portal.

**CSS Anchor Positioning** (Chrome 125+, Edge 125+):

```css
.trigger { anchor-name: --my-trigger; }
.dropdown {
  position: fixed;
  position-anchor: --my-trigger;
  top: anchor(bottom);
  left: anchor(left);
}
```

Handles viewport edges automatically via `@position-try` blocks.

**Popover + Anchor Combo**: Best pattern — combines top-layer stacking, light-dismiss, accessibility, and correct positioning.

**Portal/Teleport Pattern**: In React (`createPortal`) or Vue (`<Teleport>`), render dropdowns at the document root and position with `getBoundingClientRect()` + `position: fixed`. Recalculate on scroll and resize.

**Semantic z-index scale** (never arbitrary values):
```css
--z-dropdown: 100;
--z-sticky: 200;
--z-modal-backdrop: 300;
--z-modal: 400;
--z-toast: 500;
--z-tooltip: 600;
```

## Destructive Actions: Undo > Confirm

Confirmation dialogs get clicked through without reading. Undo is a better UX:

1. Remove the item immediately
2. Show an undo toast (5–10 seconds)
3. Perform actual deletion after the toast expires

Use confirmation dialogs only for truly irreversible, high-cost, or batch operations — not routine interactions.

## Keyboard Navigation Patterns

**Roving tabindex**: For component groups (tabs, menu items), one item is tabbable at a time. Tab advances to the next component; arrow keys navigate within the group.

**Skip links**: Provide skip-to-content links for keyboard users. Hide off-screen, reveal on focus:

```css
.skip-link { position: absolute; transform: translateY(-100%); }
.skip-link:focus { transform: translateY(0); }
```

## Gesture Discoverability

Swipe-to-delete and similar gestures are invisible. Always hint at their existence:
- **Partial reveal**: Show action button peeking from the edge
- **Onboarding**: Coach marks on first use
- **Fallback**: Always provide a visible alternative (menu with "Delete")

Never rely on gestures as the sole method for performing actions.

## Anti-Patterns

- Removing focus indicators without alternatives
- Placeholder text as the only label
- Touch targets smaller than 44×44px
- Generic error messages ("Something went wrong")
- Custom controls without ARIA roles and keyboard support
- Hover-only functionality (touch users can't hover)
- `z-index: 9999` (use the semantic scale)
- `position: absolute` dropdowns inside `overflow: hidden` containers
