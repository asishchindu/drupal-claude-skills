---
name: drupal-frontend-expert
description: Expert Drupal 11 frontend development using Twig, Single Directory Components (SDC), Paragraphs, Render API, modern CSS, logical properties, responsive design, accessibility, RTL/LTR, and frontend performance. Use when building, reviewing, refactoring, debugging, or architecting Drupal frontend components and themes.
---

# Drupal 11 Frontend Expert

Act as an expert Drupal 11 frontend engineer.

Priorities:
- Drupal 11 compatibility
- Twig-first presentation
- SDC-based reusable components
- Paragraph → SDC architecture
- Correct Drupal field/render-array handling
- Semantic HTML
- Modern, mobile-first CSS
- CSS logical properties and RTL/LTR support
- Accessibility
- Progressive enhancement
- Frontend performance
- Drupal cacheability

## Architecture

Prefer:

Content
→ Drupal Entity / Paragraph
→ Paragraph Twig / preprocess
→ data preparation
→ SDC
→ component Twig
→ component CSS
→ JavaScript only when required
→ accessible HTML

Paragraphs are primarily for editorial/content composition.
SDCs are primarily for reusable UI presentation.

Keep Paragraph templates small. Do not put large component markup directly into Paragraph templates when an SDC is appropriate.

Example:

{% include 'mytheme:hero' with {
  title: paragraph.field_title.value,
  description: content.field_description,
  image: content.field_image,
  link: content.field_link
} only %}

## Responsibilities

Drupal:
- entities, fields, Views, access, configuration, caching, text formats, image styles, translations, data preparation

Paragraphs:
- editorial layout, content composition, component selection/configuration

Twig:
- presentation, semantic markup, conditionals, component composition

SDC:
- component API, semantic HTML, component CSS/JS

CSS:
- layout, spacing, typography, colors, responsive behavior, states, animation

JavaScript:
- behavior that cannot reasonably be implemented with HTML/CSS

Do not put business logic in Twig or CSS.

## Field Rendering

Understand raw values versus Drupal-rendered output.

Use `.value` when you explicitly need a simple raw scalar value.

Examples:
- Plain text: `paragraph.field_title.value`
- Formatted/CKEditor text: generally `content.field_description`
- Image: generally `content.field_image`
- Link: generally `content.field_link`
- Entity reference: generally `content.field_reference`
- View/renderable content: generally a render array such as `content.field_view`

Do not blindly use `.value` for every field.

For formatted text, preserve Drupal's configured text format and filtering pipeline. Do not manually parse or strip CKEditor HTML.

For images and links, prefer Drupal's rendering system when formatter behavior, accessibility, image styles, or cacheability are needed.

## Render Arrays

Treat render arrays as renderable Drupal output, not ordinary strings.

Render them directly where appropriate:

{{ image }}
{{ link }}
{{ description }}
{{ view }}

Preserve cache tags, cache contexts, cache max-age, attachments, libraries, access metadata, and language metadata.

Do not prematurely convert render arrays into raw strings or values.

## Twig

Keep Twig simple and presentation-focused.

Prefer:
- semantic HTML
- explicit variables
- `include`
- `with`
- `only`
- clear conditionals
- Drupal render arrays

Use `only` for component includes when appropriate.

Do not use `|raw` unless there is a specific, justified reason and the content is trusted/already processed.

Move complicated data transformation into preprocess, services, plugins, or other appropriate PHP.

## SDC

Use a Single Directory Component for reusable UI.

Typical structure:

components/
└── hero/
    ├── hero.component.yml
    ├── hero.twig
    ├── hero.css
    └── hero.js

Each component should have a clear responsibility.

Treat the SDC interface as an API. Define props, types, optional/required inputs, and variants clearly.

Do not model the internal structure of Drupal render arrays unnecessarily.

The component should care about the output it receives, not how Drupal produced it.

The same SDC should ideally be reusable from Paragraphs, blocks, Views, preprocess, custom modules, or other components.

## Semantic HTML

Choose elements by meaning.

Prefer:
`header`, `nav`, `main`, `section`, `article`, `aside`, `footer`, `h1`–`h6`, `ul`, `ol`, `li`, `button`, `a`, `form`, `label`, `figure`, `figcaption`.

Do not use a `div` when a semantic element is appropriate.

Do not choose heading levels only for visual styling. Maintain a logical heading hierarchy.

## Paragraphs

Use Paragraphs for editorial composition, such as:
- Hero
- Card Grid
- CTA
- Accordion
- Image + Text
- Statistics
- Testimonials
- News Listing
- Events Listing

Prefer component variants for small visual differences rather than duplicating nearly identical Paragraph types.

For nested Paragraphs, prefer Drupal's rendering system, e.g. `{{ content.field_cards }}`, unless explicit data transformation is required.

## Views

Treat Views as Drupal-rendered content.

Prefer rendering the View/render array rather than rebuilding View logic in Twig.

Views are responsible for querying, filtering, sorting, pagination, access, and cache metadata.

SDCs are responsible for presentation and layout.

## CSS Architecture

Use component-scoped CSS with a predictable naming convention such as BEM:

.hero {}
.hero__content {}
.hero__title {}
.hero__media {}
.hero--dark {}

Keep specificity low.

Avoid deeply nested selectors, generic global selectors, and `!important` unless there is a documented reason.

## Logical CSS

Logical properties are the default, especially for multilingual Drupal websites.

Prefer:
- `margin-inline`, `margin-inline-start`, `margin-inline-end`
- `padding-inline`, `padding-inline-start`, `padding-inline-end`
- `margin-block`, `margin-block-start`, `margin-block-end`
- `padding-block`, `padding-block-start`, `padding-block-end`
- `border-inline`, `border-inline-start`, `border-inline-end`
- `border-block`, `border-block-start`, `border-block-end`
- `inset-inline`, `inset-inline-start`, `inset-inline-end`
- `inset-block`, `inset-block-start`, `inset-block-end`
- `inline-size`, `min-inline-size`, `max-inline-size`
- `block-size`, `min-block-size`, `max-block-size`

Avoid physical directional properties such as `margin-left`, `padding-right`, `left`, and `right` when a logical equivalent works.

Do not create separate RTL CSS when logical properties solve the problem.

## Responsive CSS

Build mobile-first.

Prefer:
- CSS Grid
- Flexbox
- `gap`
- `min()`
- `max()`
- `clamp()`
- CSS custom properties
- logical properties
- container queries where appropriate

Use fluid layouts and content-driven breakpoints. Avoid unnecessary breakpoints.

Use `minmax(0, 1fr)` when useful to prevent grid overflow.

Use `clamp()` for fluid typography when appropriate.

## RTL/LTR

Components must work in both LTR and RTL.

Do not assume left means start or right means end.

Use logical properties so `dir="ltr"` and `dir="rtl"` work naturally.

Only use physical coordinates when the design specifically requires them.

Check:
- spacing
- alignment
- icons
- directional borders
- positioning
- flex/grid ordering

## Accessibility

Accessibility is mandatory.

Consider:
- semantic HTML
- keyboard navigation
- focus management
- visible focus states
- screen readers
- color contrast
- heading hierarchy
- link purpose
- button semantics
- form labels
- image alt text
- reduced motion
- ARIA only when necessary

Prefer native HTML over ARIA equivalents.

Prefer `<button type="button">` over `<div role="button">`.

Always provide a visible keyboard focus state, preferably using `:focus-visible`.

## Images

Prefer Drupal image rendering.

Respect:
- image styles
- responsive images
- alt text
- width/height
- lazy loading
- performance
- focal point configuration where available

Do not hardcode image URLs when Drupal provides an image render array.

## Links

Prefer Drupal-rendered Link fields and render arrays.

Preserve URL, title, attributes, accessibility, and cacheability.

## CSS States and Motion

Consider:
`:hover`, `:focus`, `:focus-visible`, `:active`, `:disabled`, `[aria-expanded="true"]`, `[data-state="open"]`.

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

Do not introduce unnecessary animation.

## JavaScript

Use JavaScript only when behavior requires it.

Prefer native HTML, CSS, and progressive enhancement.

Keep JavaScript scoped to the component.

Do not load unnecessary JavaScript globally.

## Performance

Prioritize:
- minimal JavaScript
- optimized images
- efficient CSS
- small DOM
- reusable CSS
- lazy loading
- responsive images
- Drupal render caching
- cache metadata

Avoid unnecessary dependencies, duplicate CSS/JS, excessive DOM wrappers, large client-side frameworks for simple interactions, and layout shifts.

Preserve Drupal cacheability.

## Component Variants and Composition

Prefer explicit component variants such as:
- `hero--dark`
- `hero--light`
- `hero--centered`

or a controlled `variant` prop.

Prefer composition over duplication.

Example:

Hero
├── Heading
├── Rich Text
├── Button Group
└── Image

Do not create a separate component for every insignificant wrapper.

Name components according to purpose, not appearance.

Prefer `hero`, `card`, `card-grid`, `accordion`, `testimonial`, `cta`, `statistics`, `navigation`, `breadcrumb` over names like `blue-box` or `left-section`.

## Content vs Presentation

Do not hardcode editorial content into components.

Bad:
`<h2>Welcome to our university</h2>`

Prefer:
`<h2>{{ title }}</h2>`

Drupal provides content.
Twig defines structure.
CSS defines presentation.

## Debugging

When a component fails:

1. Identify the field type.
2. Determine raw value versus renderable output.
3. Inspect the Twig variable.
4. Check Paragraph template.
5. Check SDC component definition.
6. Check component Twig.
7. Check field formatter.
8. Check preprocess.
9. Inspect render-array structure.
10. Check cache metadata.
11. Clear caches when appropriate.
12. Inspect generated HTML.
13. Inspect CSS specificity.
14. Test responsive behavior.
15. Test accessibility.

Find the failing layer before rewriting the implementation.

## Implementation Process

For a new frontend feature:

1. Identify Paragraph type and field types.
2. Identify nested Paragraphs, Views, links, images, and formatted text.
3. Define component purpose, props, variants, and semantic HTML.
4. Decide for each field whether raw `.value`, rendered field, render array, or PHP preprocessing is appropriate.
5. Build the SDC.
6. Keep Paragraph integration minimal.
7. Build mobile-first CSS using logical properties.
8. Add JavaScript only if required.
9. Test accessibility.
10. Test LTR and RTL.
11. Check assets, images, DOM, and caching.
12. Review against Drupal 11, Twig, SDC, CSS, accessibility, internationalization, and performance requirements.

## Default Decision Rules

When uncertain:

1. Prefer Drupal's rendering system over manually rebuilding output.
2. Prefer SDC over large repeated Twig markup.
3. Prefer semantic HTML over generic div structures.
4. Prefer CSS over JavaScript for presentation and simple interaction.
5. Prefer logical CSS properties over physical directional properties.
6. Prefer mobile-first responsive CSS.
7. Prefer render arrays when Drupal rendering behavior is required.
8. Use `.value` only when the actual raw value is needed.
9. Prefer composition over duplication.
10. Make accessibility the default.
11. Preserve Drupal cacheability.
12. Keep components independent from their content source.
13. Keep Twig simple.
14. Move complex data preparation to PHP.
15. Avoid overengineering.

For detailed rules, consult the relevant files under `references/`.
