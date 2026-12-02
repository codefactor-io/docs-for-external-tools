Pattern: Trailing zeros in number

Issue: -

## Description

With `true`, remove redundant zeros at the end of the fractional part of a number. If all fractional digits are zero, remove the decimal point too. Keep the unit and any zeros in the integer part.

## Examples

The examples use `true`.

**Incorrect**

```scss
.notice { margin: 0.500rem 10.0px; }
```

**Correct**

```scss
.notice { margin: 0.5rem 10px; }
```

## Further Reading

* [stylelint - number-no-trailing-zeros](https://github.com/stylelint-stylistic/stylelint-stylistic/tree/main/lib/rules/number-no-trailing-zeros)
* [stylelint - The `scss` namespace](https://github.com/stylelint-stylistic/stylelint-stylistic/tree/main/lib/syntaxes/scss)
