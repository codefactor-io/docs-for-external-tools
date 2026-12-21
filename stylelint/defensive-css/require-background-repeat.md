Pattern: Missing `background-repeat` for background image

Issue: -

## Description

Background and mask images repeat by default. Set `background-repeat` or `mask-repeat` explicitly to avoid unintended tiling.

## Examples

Example of **incorrect** code:

```css
.banner {
  background-image: url("logo.svg");
}
```

Example of **correct** code:

```css
.banner {
  background-image: url("logo.svg");
  background-repeat: no-repeat;
}
```

## Further Reading

* [Defensive CSS - require-background-repeat](https://github.com/yuschick/stylelint-plugin-defensive-css#require-background-repeat)
