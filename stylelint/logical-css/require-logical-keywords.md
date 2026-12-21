Pattern: Physical CSS keyword instead of logical keyword

Issue: -

## Description

Use logical keywords so styles adapt to the writing mode and text direction. For example, `text-align: start` aligns text to the left in English and to the right in Arabic.

## Examples

Example of **incorrect** code:

```css
.label {
  text-align: left;
}
```

Example of **correct** code:

```css
.label {
  text-align: start;
}
```

## Further Reading

* [Logical CSS - require-logical-keywords](https://github.com/yuschick/stylelint-plugin-logical-css#require-logical-keywords)
