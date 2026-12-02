Pattern: Malformed whitespace before `:` of declaration

Issue: -

## Description

Use `"never"` to place the colon immediately after a property name. Use `"always"` to put one space before the colon.

## Examples

The examples use `"never"`.

**Incorrect**

```scss
.notice { color : navy; }
```

**Correct**

```scss
.notice { color: navy; }
```

## Further Reading

* [stylelint - declaration-colon-space-before](https://github.com/stylelint-stylistic/stylelint-stylistic/tree/main/lib/rules/declaration-colon-space-before)
* [stylelint - The `scss` namespace](https://github.com/stylelint-stylistic/stylelint-stylistic/tree/main/lib/syntaxes/scss)
