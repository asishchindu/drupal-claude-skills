# SDC Reference

## Structure

components/
└── hero/
    ├── hero.component.yml
    ├── hero.twig
    ├── hero.css
    └── hero.js

Each component should have one clear responsibility.

## Component API

Treat `component.yml` as an API contract.

Define:
- props
- types
- required/optional values
- variants
- slots when appropriate

Example:

name: Hero
status: stable

props:
  type: object
  properties:
    title:
      type: string
    description:
      type: object
    image:
      type: object
    link:
      type: object

Do not attempt to model every internal property of a Drupal render array.

## Component Twig

<section class="hero">
  <div class="hero__content">
    {% if title %}
      <h1 class="hero__title">{{ title }}</h1>
    {% endif %}

    {% if description %}
      <div class="hero__description">{{ description }}</div>
    {% endif %}

    {% if link %}
      <div class="hero__actions">{{ link }}</div>
    {% endif %}
  </div>

  {% if image %}
    <div class="hero__media">{{ image }}</div>
  {% endif %}
</section>

The component owns semantic structure.

## Reuse

An SDC should ideally not care whether its input came from a Paragraph, block, View, preprocess, or custom module.

Prefer composition and controlled variants over duplicated components.
