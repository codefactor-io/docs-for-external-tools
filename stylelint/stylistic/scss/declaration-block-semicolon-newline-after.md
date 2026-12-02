Pattern: Malformed newline after `;` of declaration block

Issue: -

## Description

With `"always"`, start the next declaration on a new line after each separating semicolon. An end-of-line comment can follow the semicolon. The final semicolon falls outside this check.

Use `"always-multi-line"` to require the newline only in multiline blocks, or `"never-multi-line"` to disallow whitespace after separating semicolons in those blocks.

## Examples

The examples use `"always-multi-line"`.

**Incorrect**

```scss
.notice {
  color: navy; padding: 1rem;
}
```

**Correct**

```scss
.notice {
  color: navy;
  padding: 1rem;
}
```

## Further Reading

* [stylelint - declaration-block-semicolon-newline-after](https://github.com/stylelint-stylistic/stylelint-stylistic/tree/main/lib/rules/declaration-block-semicolon-newline-after)
* [stylelint - The `scss` namespace](https://github.com/stylelint-stylistic/stylelint-stylistic/tree/main/lib/syntaxes/scss)
