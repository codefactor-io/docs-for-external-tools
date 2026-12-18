Pattern: Missing `scrollbar-gutter` on scroll container

Issue: -

## Description

When a scrollbar takes up space, its appearance can shift the layout. Use `scrollbar-gutter: stable` to reserve that space before the scrollbar appears.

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
  scrollbar-gutter: stable;
}
```

## Further Reading

* [Defensive CSS - require-scrollbar-gutter](https://github.com/yuschick/stylelint-plugin-defensive-css#require-scrollbar-gutter)
