# Twig Reference

## Principles
- Twig is presentation-focused.
- Keep templates small and readable.
- Prefer semantic HTML.
- Prefer explicit variables.
- Use `include ... with ... only` for component boundaries.
- Do not put business logic or complicated data transformation in Twig.

## Field Values
Use `.value` only when the raw scalar value is actually needed.

Use Drupal-rendered fields when formatter/text-format behavior is required.

Examples:
- Plain text: `paragraph.field_title.value`
- Formatted text: `content.field_description`
- Image: `content.field_image`
- Link: `content.field_link`
- Entity reference: `content.field_reference`
- View/renderable content: a render array such as `content.field_view`

## Includes

{% include 'mytheme:card' with {
  title: title,
  description: description
} only %}

Use `only` to keep component APIs explicit.

## Escaping

Avoid `|raw`. Only bypass escaping for trusted, already-processed output when there is a specific reason.

Do not strip or manually parse CKEditor HTML.

## Composition

Paragraph Twig should generally connect Drupal content to SDCs:

{% include 'mytheme:hero' with {
  title: paragraph.field_title.value,
  description: content.field_description,
  image: content.field_image,
  link: content.field_link
} only %}

The SDC owns component markup.
