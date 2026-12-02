Pattern: Incorrect spacing before bang

Issue: -

## Description

Use `"always"` to put one space between a declaration value and the `!` in `!important`. Use `"never"` to join the value and `!` without whitespace.

## Examples

The examples use `"always"`.

**Incorrect**

```scss
.notice { color: navy!important; }
```

**Correct**

```scss
.notice { color: navy !important; }
```

## Further Reading

* [stylelint - declaration-bang-space-before](https://github.com/stylelint-stylistic/stylelint-stylistic/tree/main/lib/rules/declaration-bang-space-before)
* [stylelint - The `scss` namespace](https://github.com/stylelint-stylistic/stylelint-stylistic/tree/main/lib/syntaxes/scss)
