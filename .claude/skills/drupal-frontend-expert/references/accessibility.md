# Accessibility Reference

Accessibility is a default requirement.

## Semantic HTML

Prefer native semantics:
- button
- a
- nav
- main
- section
- article
- header
- footer
- form
- label
- headings
- lists

Do not use ARIA to recreate native HTML.

Prefer:
<button type="button">Open menu</button>

over:
<div role="button">Open menu</div>

## Keyboard

Test:
- Tab
- Shift+Tab
- Enter
- Space
- Escape
- arrow keys where appropriate

Provide visible focus states, preferably with `:focus-visible`.

## Content

Check:
- logical heading hierarchy
- meaningful link text
- form labels
- alt text
- accessible names
- screen-reader behavior

## Color and Motion

Ensure sufficient contrast.

Respect:
`prefers-reduced-motion: reduce`

Do not remove focus indicators without replacing them.

## Images

Use meaningful alt text for informative images.

Handle decorative images appropriately.

## Interactive Components

For accordions, dialogs, tabs, menus, etc.:
- use correct native controls where possible
- maintain keyboard support
- maintain focus behavior
- expose state correctly
- use ARIA only when needed
