Pattern: Invalid CSS selector

Issue: -

## Description

A selector contains invalid CSS syntax, such as an incomplete formula in `:nth-child()`. In an ordinary comma-separated selector list, one invalid selector causes the browser to ignore the whole style rule. Correct the syntax so the browser can apply the declarations.

This rule is for CSS, not SCSS or Less.

## Examples

Example of **incorrect** code:

```css
.item:nth-child(2n+) {
  background-color: lightgray;
}
```

Example of **correct** code:

```css
.item:nth-child(2n+1) {
  background-color: lightgray;
}
```

## Further Reading

* [Stylelint - selector-no-invalid](https://stylelint.io/user-guide/rules/selector-no-invalid/)
