# Product Register

When design serves the product: app UIs, admin dashboards, settings panels, data tables, tools, authenticated surfaces, anything where the user is in a task.

## The Product Slop Test

Would users skilled in category-leading tools trust this interface, or hesitate due to subtle misalignments? Failure manifests as purposeless ornamentation: over-embellished buttons, incompatible form elements, unnecessary animations, non-standard interaction patterns.

The foundation is earned familiarity: "The tool should disappear into the task."

## Typography

- System font stacks provide native platform consistency
- Single typeface family suffices for most product interfaces
- Fixed rem scaling (not fluid `clamp()`) — predictable, never shifts unexpectedly
- Moderate scale ratios (1.125–1.2) reduce visual noise
- Prose maintains traditional line length (65–75ch)

## Color

- Restrained approach as baseline standard
- State-rich semantic vocabulary: hover, focus, active, disabled, error, success, warning
- Accent colors reserved for primary actions, current selection, and state indicators only — not decoration
- Secondary neutral layer for secondary surfaces

## Layout

- Predictable grid structures enhance navigation speed
- Established patterns (navigation, breadcrumbs, tabs) function as features — don't reinvent them
- Responsive behavior driven by structural breakpoints

## Components

- Every interactive component requires complete state coverage: default, hover, focus, active, disabled, loading, error, success
- Skeleton states preferred over centered loading indicators
- Empty states should educate users about functionality
- Unified affordance vocabulary across all surfaces

## Motion

- Transition duration: 150–250ms
- Motion communicates state changes, not decoration
- Eliminate orchestrated page-load sequences
- No animations purely for visual interest

## Product Bans (on top of shared absolute bans)

- Decorative animations lacking functional purpose
- Visual inconsistencies in component presentation
- Display typefaces in labels or buttons
- Reinvented standard interface patterns
- Saturated colors on inactive elements

## Product Permissions

- System and familiar sans-serif defaults
- Standard navigation structures
- Dense information layouts when needed
- Consistency as primary design virtue
