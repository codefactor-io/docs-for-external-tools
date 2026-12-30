Pattern: Missing interpolation for function in custom property

Issue: -

## Description

Sass does not evaluate the values of CSS custom properties, so a Sass function call there is written to the CSS as plain text. Sass reports no error, which makes the bug easy to miss. Wrap the call in `#{}` so Sass runs it.

The rule checks namespaced calls such as `math.div()`, global Sass functions such as `lighten()`, and functions defined with `@function` in the same file. CSS functions such as `var()` and `calc()` are not reported.

## Examples

Example of **incorrect** code:

```scss
.card {
  --gap: math.div(16px, 2);
}
```

Example of **correct** code:

```scss
.card {
  --gap: #{math.div(16px, 2)};
}
```

## Further Reading

* [stylelint-scss - function-no-missing-interpolation-in-custom-property](https://github.com/stylelint-scss/stylelint-scss/blob/master/src/rules/function-no-missing-interpolation-in-custom-property/README.md)
