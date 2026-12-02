Pattern: Missing end-of-source newline

Issue: -

## Description

With `true`, every nonempty SCSS file must end with a newline. This includes files whose last line is a `//` comment. An empty file also passes.

## Examples

These JSON strings show the exact file contents. `\n` represents one newline character.

**Incorrect**

```json
"// Theme overrides"
```

**Correct**

```json
"// Theme overrides\n"
```

## Further Reading

* [stylelint - no-missing-end-of-source-newline](https://github.com/stylelint-stylistic/stylelint-stylistic/tree/main/lib/rules/no-missing-end-of-source-newline)
* [stylelint - The `scss` namespace](https://github.com/stylelint-stylistic/stylelint-stylistic/tree/main/lib/syntaxes/scss)
