Pattern: Invalid selector

Issue: -

## Description

A selector contains invalid syntax, such as an extra comma or a combinator after a pseudo-element. In an ordinary comma-separated selector list, one invalid selector causes the browser to ignore the whole style rule. Correct the syntax so the browser can apply the declarations.

This rule understands Sass syntax: parent selector suffixes such as `&-1`, placeholder selectors such as `%placeholder`, and `//` comments. Selectors with interpolation, such as `.a-#{$b}`, are not checked.

Turn off the core `selector-no-invalid` rule when you use this one.

## Examples

Example of **incorrect** code:

```scss
.title,, .subtitle {
  color: navy;
}

.item::before span {
  color: navy;
}
```

Example of **correct** code:

```scss
.title, .subtitle {
  color: navy;
}

.item span::before {
  color: navy;
}
```

## Further Reading

* [stylelint-scss - selector-no-invalid](https://github.com/stylelint-scss/stylelint-scss/blob/master/src/rules/selector-no-invalid/README.md)
