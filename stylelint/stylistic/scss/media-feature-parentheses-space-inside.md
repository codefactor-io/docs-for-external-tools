Pattern: Incorrect spacing inside media feature parentheses

Issue: -

## Description

Use `"never"` to keep a media feature flush with its parentheses, or `"always"` to put one space inside each parenthesis. The check applies to each parenthesized feature in a media query.

## Examples

The examples use `"never"`.

**Incorrect**

```scss
@media ( min-width: 40rem ) {
  .notice { display: block; }
}
```

**Correct**

```scss
@media (min-width: 40rem) {
  .notice { display: block; }
}
```

## Further Reading

* [stylelint - media-feature-parentheses-space-inside](https://github.com/stylelint-stylistic/stylelint-stylistic/tree/main/lib/rules/media-feature-parentheses-space-inside)
* [stylelint - The `scss` namespace](https://github.com/stylelint-stylistic/stylelint-stylistic/tree/main/lib/syntaxes/scss)
