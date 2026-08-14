# CSS Logical Properties and RTL/LTR

Logical CSS is the default for Drupal frontend components, especially multilingual sites.

## Inline

Prefer:
- margin-inline
- margin-inline-start
- margin-inline-end
- padding-inline
- padding-inline-start
- padding-inline-end
- border-inline
- border-inline-start
- border-inline-end
- inset-inline
- inset-inline-start
- inset-inline-end
- inline-size
- min-inline-size
- max-inline-size

## Block

Prefer:
- margin-block
- margin-block-start
- margin-block-end
- padding-block
- padding-block-start
- padding-block-end
- border-block
- border-block-start
- border-block-end
- inset-block
- inset-block-start
- inset-block-end
- block-size
- min-block-size
- max-block-size

## Examples

.hero {
  padding-inline: 2rem;
  padding-block: 4rem;
}

.dropdown {
  inset-inline-end: 0;
}

.card {
  border-inline-start: 4px solid currentColor;
}

.container {
  inline-size: 100%;
  max-inline-size: 1200px;
}

Avoid physical properties such as:
- margin-left
- margin-right
- padding-left
- padding-right
- left
- right

when logical equivalents work.

## RTL

Components must work with:

dir="ltr"

and:

dir="rtl"

Do not assume left means start or right means end.

Do not create separate RTL CSS when logical properties solve the problem.

Check:
- spacing
- alignment
- icons
- borders
- positioning
- flex/grid ordering

Use physical coordinates only when the design intentionally requires a physical screen position.
