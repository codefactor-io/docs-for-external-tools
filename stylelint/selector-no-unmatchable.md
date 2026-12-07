Pattern: CSS selector that cannot match

Issue: -

## Description

A selector can have valid CSS syntax but still never match. For example, `label:checked` cannot match because a `<label>` does not have a checked state. Select the element that can have that state, such as a checkbox or radio button, or remove the selector if it is unnecessary.

This rule also checks selectors resolved from native CSS nesting. It is not intended for SCSS or Less.

## Examples

Example of **incorrect** code:

```css
label:checked {
  outline: 2px solid currentColor;
}
```

Example of **correct** code:

```css
input:checked {
  outline: 2px solid currentColor;
}
```

## Further Reading

* [Stylelint - selector-no-unmatchable](https://stylelint.io/user-guide/rules/selector-no-unmatchable/)
