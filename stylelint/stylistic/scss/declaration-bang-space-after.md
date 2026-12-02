Pattern: Incorrect spacing after bang

Issue: -

## Description

Use `"never"` to write `important` immediately after `!`, or `"always"` to put one space between them.

## Examples

The examples use `"never"`.

**Incorrect**

```scss
.notice { color: navy ! important; }
```

**Correct**

```scss
.notice { color: navy !important; }
```

## Further Reading

* [stylelint - declaration-bang-space-after](https://github.com/stylelint-stylistic/stylelint-stylistic/tree/main/lib/rules/declaration-bang-space-after)
* [stylelint - The `scss` namespace](https://github.com/stylelint-stylistic/stylelint-stylistic/tree/main/lib/syntaxes/scss)
