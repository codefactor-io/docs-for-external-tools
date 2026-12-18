Pattern: Physical CSS property instead of logical property

Issue: -

## Description

Use logical properties when a layout should follow the writing mode or text direction. For example, `margin-inline-start` follows the start of the line, while `margin-left` always targets the left edge.

## Examples

Example of **incorrect** code:

```css
.card {
  margin-left: 1rem;
}
```

Example of **correct** code:

```css
.card {
  margin-inline-start: 1rem;
}
```

## Further Reading

* [Logical CSS - require-logical-properties](https://github.com/yuschick/stylelint-plugin-logical-css#require-logical-properties)
