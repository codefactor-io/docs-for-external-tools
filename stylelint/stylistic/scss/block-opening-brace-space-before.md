Pattern: Malformed whitespace before `{` of block

Issue: -

## Description

Use `"always"` for one space before the opening `{` of a block, or `"never"` for no whitespace. Append `-single-line` or `-multi-line` to either option to check only blocks with that layout. Use `ignoreAtRules` or `ignoreSelectors` to exempt matching blocks.

## Examples

The examples use `"always"`.

**Incorrect**

```scss
.notice{ color: navy; }
```

**Correct**

```scss
.notice { color: navy; }
```

## Further Reading

* [stylelint - block-opening-brace-space-before](https://github.com/stylelint-stylistic/stylelint-stylistic/tree/main/lib/rules/block-opening-brace-space-before)
* [stylelint - The `scss` namespace](https://github.com/stylelint-stylistic/stylelint-stylistic/tree/main/lib/syntaxes/scss)
