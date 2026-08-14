# Modern CSS Reference

## Architecture

Use component-scoped CSS and predictable names such as BEM:

.hero {}
.hero__content {}
.hero__title {}
.hero__media {}
.hero--dark {}

Keep specificity low.

Avoid:
- deeply nested selectors
- generic global selectors that collide
- `!important` unless justified
- inline CSS

## Layout

Prefer:
- CSS Grid
- Flexbox
- gap
- min()
- max()
- clamp()
- CSS custom properties
- logical properties
- container queries when appropriate

Example:

.hero {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 2rem;
}

Use `minmax(0, 1fr)` where appropriate to prevent overflow.

## Responsive

Build mobile-first.

.component {
  ...
}

@media (min-width: 768px) {
  .component {
    ...
  }
}

Use breakpoints only when the content/layout requires them.

## Fluid Typography

.hero__title {
  font-size: clamp(2rem, 5vw, 4rem);
}

## Custom Properties

Use CSS variables for design tokens:

:root {
  --space-sm: 0.5rem;
  --space-md: 1rem;
  --space-lg: 2rem;
}

Use tokens consistently.

## States

Consider:
:hover
:focus
:focus-visible
:active
:disabled
[aria-expanded="true"]
[data-state="open"]

Always preserve visible keyboard focus.

## Motion

Respect reduced motion:

@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    animation-duration: 0.01ms;
    animation-iteration-count: 1;
    transition-duration: 0.01ms;
    scroll-behavior: auto;
  }
}
