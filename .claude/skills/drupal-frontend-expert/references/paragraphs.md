# Paragraphs → SDC Reference

Paragraphs are primarily editorial/content composition.

Typical Paragraphs:
- Hero
- Card Grid
- CTA
- Accordion
- Image + Text
- Statistics
- Testimonials
- News Listing
- Events Listing

## Integration

Keep Paragraph templates small:

{% include 'mytheme:hero' with {
  title: paragraph.field_title.value,
  description: content.field_description,
  image: content.field_image,
  link: content.field_link
} only %}

## Field Decisions

Simple scalar:
`paragraph.field_title.value`

Formatted text:
`content.field_description`

Image:
`content.field_image`

Link:
`content.field_link`

Entity reference:
`content.field_reference`

View:
`content.field_view` or another appropriate render array

## Nested Paragraphs

Prefer Drupal rendering:

{{ content.field_cards }}

Do not manually loop over Paragraph entities unless explicit transformation/inspection is required.

Let Drupal handle rendering, access, caching, language, and field formatters when appropriate.

## Variants

Use variants for small visual differences instead of duplicating nearly identical Paragraph types.

Examples:
- hero--dark
- hero--light
- hero--centered

The component should remain independent of the specific Paragraph content source.
