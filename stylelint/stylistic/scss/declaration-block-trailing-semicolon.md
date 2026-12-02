Pattern: Malformed trailing `;` in declaration block

Issue: -

## Description

With `"always"`, end the last declaration in a block with a semicolon, even when a `//` comment follows it. With `"never"`, omit the final semicolon. A block that ends with a nested rule or an at-rule with its own block is exempt. To exempt blocks with a single declaration, set `ignore` to `["single-declaration"]`.

## Examples

The examples use `"always"`.

**Incorrect**

```scss
.notice {
  padding: 1rem;
  color: navy // Keep the text readable.
}
```

**Correct**

```scss
.notice {
  padding: 1rem;
  color: navy; // Keep the text readable.
}
```

## Further Reading

* [stylelint - declaration-block-trailing-semicolon](https://github.com/stylelint-stylistic/stylelint-stylistic/tree/main/lib/rules/declaration-block-trailing-semicolon)
* [stylelint - The `scss` namespace](https://github.com/stylelint-stylistic/stylelint-stylistic/tree/main/lib/syntaxes/scss)
