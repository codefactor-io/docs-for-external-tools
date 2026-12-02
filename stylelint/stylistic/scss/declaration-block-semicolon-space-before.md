Pattern: Malformed whitespace before `;` of declaration block

Issue: -

## Description

Use `"never"` to place a declaration’s semicolon directly after its value, or `"always"` to put one space before it. The `"never-single-line"` and `"always-single-line"` options limit the check to blocks written on one line.

## Examples

The examples use `"never"`.

**Incorrect**

```scss
.notice { color: navy ; }
```

**Correct**

```scss
.notice { color: navy; }
```

## Further Reading

* [stylelint - declaration-block-semicolon-space-before](https://github.com/stylelint-stylistic/stylelint-stylistic/tree/main/lib/rules/declaration-block-semicolon-space-before)
* [stylelint - The `scss` namespace](https://github.com/stylelint-stylistic/stylelint-stylistic/tree/main/lib/syntaxes/scss)
