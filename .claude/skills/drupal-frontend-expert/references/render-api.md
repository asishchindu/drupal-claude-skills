# Drupal Render API Reference

A Drupal render array is renderable output, not an ordinary string.

Examples:
- fields
- formatted text
- images
- links
- entities
- Views
- blocks
- forms
- menus

Render directly:

{{ image }}
{{ link }}
{{ description }}
{{ view }}

## Preserve Cacheability

When working with render arrays, preserve:
- cache tags
- cache contexts
- cache max-age
- attachments
- libraries
- access metadata
- language metadata

Do not prematurely convert render arrays to strings.

## Raw Value vs Render Array

Use raw values when you need actual data.

Use render arrays when you need Drupal-rendered output.

Do not bypass Drupal formatters, image styles, text formats, or cacheability just to simplify a template.

## Formatted Text

For CKEditor/formatted text, prefer Drupal's processed rendering pipeline.

If processed text is needed without a field wrapper, prepare a proper processed-text render array in PHP instead of dumping the raw `.value`.
