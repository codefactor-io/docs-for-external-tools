Pattern: Malformed whitespace after `:` of declaration

Issue: -

## Description

Use `"always"` to put one space between the colon and the value of a declaration, or `"never"` to remove whitespace there. With `"always-single-line"`, the check applies when the value fits on one line, even inside a multiline block.

## Examples

The examples use `"always-single-line"`.

**Incorrect**

```scss
.notice {
  color:navy;
}
```

**Correct**

```scss
.notice {
  color: navy;
}
```

## Further Reading

* [stylelint - declaration-colon-space-after](https://github.com/stylelint-stylistic/stylelint-stylistic/tree/main/lib/rules/declaration-colon-space-after)
* [stylelint - The `scss` namespace](https://github.com/stylelint-stylistic/stylelint-stylistic/tree/main/lib/syntaxes/scss)
