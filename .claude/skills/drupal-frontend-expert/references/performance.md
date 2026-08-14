# Frontend Performance Reference

Prioritize:
- minimal JavaScript
- optimized images
- responsive images
- efficient CSS
- small DOM
- reusable CSS
- lazy loading
- Drupal render caching
- cache metadata

## Avoid

- unnecessary dependencies
- duplicate CSS
- duplicate JavaScript
- excessive wrappers
- large client-side frameworks for simple behavior
- unnecessary animation
- layout shifts
- globally loaded assets used by one component

## Drupal Cacheability

Preserve:
- cache tags
- cache contexts
- cache max-age
- attachments
- libraries

Do not convert render arrays to strings prematurely.

Do not bypass Drupal rendering just to simplify frontend code.

## JavaScript

Use JS only when behavior requires it.

Prefer HTML/CSS for presentation and simple interactions.

Use progressive enhancement.

Keep component JS scoped to the component.

## Images

Prefer Drupal image styles and responsive image systems.

Consider:
- correct dimensions
- lazy loading
- responsive sources
- appropriate formats
- preventing layout shift
