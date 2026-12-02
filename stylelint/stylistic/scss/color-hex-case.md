Pattern: Inconsistent hex color case

Issue: -

## Description

Use `"lower"` or `"upper"` to set the case of the letters `a` through `f` in hex colors.

## Examples

The examples use `"lower"`.

**Incorrect**

```scss
.notice { color: #aBc; }
```

**Correct**

```scss
.notice { color: #abc; }
```

## Further Reading

* [stylelint - color-hex-case](https://github.com/stylelint-stylistic/stylelint-stylistic/tree/main/lib/rules/color-hex-case)
* [stylelint - The `scss` namespace](https://github.com/stylelint-stylistic/stylelint-stylistic/tree/main/lib/syntaxes/scss)
