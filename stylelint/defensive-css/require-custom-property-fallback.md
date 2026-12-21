Pattern: Missing fallback value in `var()`

Issue: -

## Description

If a custom property is undefined, a declaration that uses it can become invalid. Supply a fallback as the second argument to `var()`.

## Examples

Example of **incorrect** code:

```css
.link {
  color: var(--link-color);
}
```

Example of **correct** code:

```css
.link {
  color: var(--link-color, blue);
}
```

## Further Reading

* [Defensive CSS - require-custom-property-fallback](https://github.com/yuschick/stylelint-plugin-defensive-css#require-custom-property-fallback)
