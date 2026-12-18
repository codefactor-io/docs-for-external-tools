Pattern: Missing `overscroll-behavior` on scroll container

Issue: -

## Description

When a scroll container reaches its edge, scrolling can continue on a parent container. Set `overscroll-behavior: contain` to keep that scroll from moving the page behind it.

## Examples

Example of **incorrect** code:

```css
.panel {
  max-block-size: 20rem;
  overflow: auto;
}
```

Example of **correct** code:

```css
.panel {
  max-block-size: 20rem;
  overflow: auto;
  overscroll-behavior: contain;
}
```

## Further Reading

* [Defensive CSS - require-overscroll-behavior](https://github.com/yuschick/stylelint-plugin-defensive-css#require-overscroll-behavior)
