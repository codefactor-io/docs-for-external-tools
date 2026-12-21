Pattern: Missing `flex-wrap` on flex container

Issue: -

## Description

Flex items stay on one line by default and can overflow a narrow container. Use `flex-wrap: wrap` to let them move to the next line.

## Examples

Example of **incorrect** code:

```css
.tags {
  display: flex;
}
```

Example of **correct** code:

```css
.tags {
  display: flex;
  flex-wrap: wrap;
}
```

## Further Reading

* [Defensive CSS - require-flex-wrap](https://github.com/yuschick/stylelint-plugin-defensive-css#require-flex-wrap)
