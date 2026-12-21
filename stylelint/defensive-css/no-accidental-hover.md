Pattern: Use of `:hover` without a hover media query

Issue: -

## Description

On touchscreens, a hover style can linger after a tap. Wrap `:hover` styles in `@media (hover: hover)` so they apply only when the primary input supports hovering.

## Examples

Example of **incorrect** code:

```css
.button:hover {
  background-color: navy;
}
```

Example of **correct** code:

```css
@media (hover: hover) {
  .button:hover {
    background-color: navy;
  }
}
```

## Further Reading

* [Defensive CSS - no-accidental-hover](https://github.com/yuschick/stylelint-plugin-defensive-css#no-accidental-hover)
