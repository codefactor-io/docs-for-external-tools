Pattern: Malformed quotes around string

Issue: -

## Description

Use `"single"` or `"double"` to choose the quote marks around strings in declaration values and attribute selectors. By default, `avoidEscape` allows the other quote style when it avoids an escape. Quotes inside comments are ignored.

## Examples

The examples use `"double"`.

**Incorrect**

```scss
.notice::before { content: 'Note'; }
```

**Correct**

```scss
.notice::before { content: "Note"; }
```

## Further Reading

* [stylelint - string-quotes](https://github.com/stylelint-stylistic/stylelint-stylistic/tree/main/lib/rules/string-quotes)
* [stylelint - The `scss` namespace](https://github.com/stylelint-stylistic/stylelint-stylistic/tree/main/lib/syntaxes/scss)
