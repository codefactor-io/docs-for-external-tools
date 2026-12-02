Pattern: Malformed indentation

Issue: -

## Description

Set an integer for the number of spaces per indentation level, or use `"tab"` for one tab per level. Each nested block adds a level. The example uses two spaces per level in a nested selector.

`indentInsideParens` accepts `"twice"` for two extra levels on continuation lines, or `"once-at-root-twice-in-block"` for one extra level at the root and two inside blocks. Set `indentClosingBrace` to `true` to align closing braces with block contents.

Use `except` to remove the expected indent for `"block"`, `"param"`, or `"value"`. Use `ignore` to skip indentation checks for `"inside-parens"`, `"param"`, or `"value"`.

## Examples

The examples use `2`.

**Incorrect**

```scss
.notice {
  &.active {
  color: navy;
  }
}
```

**Correct**

```scss
.notice {
  &.active {
    color: navy;
  }
}
```

## Further Reading

* [stylelint - indentation](https://github.com/stylelint-stylistic/stylelint-stylistic/tree/main/lib/rules/indentation)
* [stylelint - The `scss` namespace](https://github.com/stylelint-stylistic/stylelint-stylistic/tree/main/lib/syntaxes/scss)
