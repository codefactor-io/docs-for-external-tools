Pattern: Malformed newline after `,` in selector list

Issue: -

## Description

With `"always"`, start each selector after a comma on a new line. An end-of-line comment may follow the comma. With `"always-multi-line"`, the newline is required only in multiline selector lists. `"never-multi-line"` disallows whitespace after commas in those lists.

## Examples

The examples use `"always"`.

**Incorrect**

```scss
.notice, .banner {
  color: navy;
}
```

**Correct**

```scss
.notice,
.banner {
  color: navy;
}
```

## Further Reading

* [stylelint - selector-list-comma-newline-after](https://github.com/stylelint-stylistic/stylelint-stylistic/tree/main/lib/rules/selector-list-comma-newline-after)
* [stylelint - The `scss` namespace](https://github.com/stylelint-stylistic/stylelint-stylistic/tree/main/lib/syntaxes/scss)
