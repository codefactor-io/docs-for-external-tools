Pattern: Use of deprecated selector

Issue: -

## Description

Deprecated selectors can stop working as browsers drop support. A selector the browser does not recognize can invalidate the entire style rule. Use a supported replacement where one exists, such as `:focus-visible` instead of `:focus-ring`.

## Examples

Example of **incorrect** code:

```css
a:focus-ring {
  outline: 2px solid currentColor;
}
```

Example of **correct** code:

```css
a:focus-visible {
  outline: 2px solid currentColor;
}
```

## Further Reading

* [Stylelint - selector-no-deprecated](https://stylelint.io/user-guide/rules/selector-no-deprecated/)
