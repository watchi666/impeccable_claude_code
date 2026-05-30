# Harden: Production-Ready for Edge Cases

"Designs that only work with perfect data aren't production-ready. Harden the interface against the inputs, errors, languages, and network conditions that real users will throw at it."

"Hardening is about expecting the unexpected. Real users will do things you never imagined."

## Hardening Dimensions

### Text Overflow & Wrapping

- Handle overflow through truncation, line clamping, and wrapping — not hidden cutoffs
- Use `min-width: 0` on flex items to prevent overflow
- Test with very long text, very short text, all-caps, emoji, numbers
- Never apply fixed widths to text containers
- Plan for `text-overflow: ellipsis` on single-line, `line-clamp` for multi-line

### Internationalization (i18n)

- Budget 30–40% extra space for translations (German, Finnish, Dutch expand significantly)
- Use logical CSS properties (`margin-inline-start` not `margin-left`) for RTL support
- Support UTF-8 encoding and CJK character sets
- Use the Intl API for date, time, number, and currency formatting
- Test with RTL languages (Arabic, Hebrew) — layout should mirror correctly
- Never hardcode date formats, currency symbols, or number separators

### Error Handling

Clear, specific error messages with recovery options. Differentiate by HTTP status:
- **400**: "Something's wrong with your input" + which field
- **401**: "Please sign in" + sign-in link
- **403**: "You don't have access" + how to get it
- **404**: "Not found" + navigation options
- **429**: "Too many requests, please wait X seconds"
- **500**: "Something went wrong on our end" + retry option

Never use generic "An error occurred." Never blame the user.

### Edge Cases & Boundary Conditions

Design explicitly for:
- **Empty states**: Every list, table, and feed needs an empty state
- **Loading**: Every async operation needs a loading state
- **Large datasets**: 1000+ items — virtualize, paginate, or lazy-load
- **Concurrent operations**: Multiple simultaneous edits or form submissions
- **Permission restrictions**: Elements that exist but the user can't access

### Input Validation & Sanitization

- Validate client-side for UX; **always** validate server-side for security — "Never trust client-side only"
- Set clear constraints with HTML attributes (`maxlength`, `pattern`, `min`, `max`)
- Show validation feedback at the right moment (not on first keystroke)
- Sanitize display of user-generated content (XSS prevention)

### Accessibility Resilience

- Keyboard navigation must work for all interactive elements
- Screen reader support: ARIA labels, roles, live regions for dynamic content
- `prefers-reduced-motion` respected everywhere
- High-contrast mode compatible
- Text scalable to 200% without breaking layout

### Performance Resilience

- Progressive loading — show something immediately
- Prevent memory leaks (clear event listeners, cancel pending requests on unmount)
- Debounce/throttle expensive operations (search, resize, scroll)
- Graceful degradation on slow connections (skeleton states, optimistic UI)
- Test with Network Throttling (3G, offline)

## Testing Strategies

Test with:
- Extreme text (1 character, 1000 characters, emoji, RTL, special characters)
- Multiple languages, especially those that expand 30%+
- Offline conditions and slow networks (3G throttling)
- Keyboard-only navigation
- Forced API errors and timeouts
- Large datasets (1000+ items)
- Concurrent operations (open two tabs, make conflicting edits)

## Never

- Assume perfect input
- Ignore internationalization
- Use generic error messages
- Forget offline/slow-connection scenarios
- Rely solely on client validation
- Block entire interfaces on component errors
- Hardcode date/number formats
