Pattern: Malformed leading zero for fractional number

Issue: -

## Description

Use `"always"` to write a zero before the decimal point in fractions with a magnitude below one, or `"never"` to omit it. The same convention applies to negative values and values with units.

## Examples

The examples use `"always"`.

**Incorrect**

```scss
.notice { margin-top: -.5rem; }
```

**Correct**

```scss
.notice { margin-top: -0.5rem; }
```

## Further Reading

* [stylelint - number-leading-zero](https://github.com/stylelint-stylistic/stylelint-stylistic/tree/main/lib/rules/number-leading-zero)
* [stylelint - The `scss` namespace](https://github.com/stylelint-stylistic/stylelint-stylistic/tree/main/lib/syntaxes/scss)
