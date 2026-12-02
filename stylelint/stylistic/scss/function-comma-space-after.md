Pattern: Malformed whitespace after `,` in function

Issue: -

## Description

Use `"always"` for one space after each comma between function arguments, or `"never"` for no whitespace. The `"always-single-line"` and `"never-single-line"` options check only calls written on one line. `ignoreFunctions` exempts matching functions and calls nested inside them.

## Examples

The examples use `"always"`.

**Incorrect**

```scss
.notice { transform: translate(1rem,2rem); }
```

**Correct**

```scss
.notice { transform: translate(1rem, 2rem); }
```

## Further Reading

* [stylelint - function-comma-space-after](https://github.com/stylelint-stylistic/stylelint-stylistic/tree/main/lib/rules/function-comma-space-after)
* [stylelint - The `scss` namespace](https://github.com/stylelint-stylistic/stylelint-stylistic/tree/main/lib/syntaxes/scss)
