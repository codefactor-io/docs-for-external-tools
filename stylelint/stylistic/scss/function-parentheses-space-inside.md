Pattern: Incorrect spacing inside function parentheses

Issue: -

## Description

Use `"never"` to keep function arguments flush with both parentheses. Use `"always"` to put one space after the opening parenthesis and before the closing parenthesis. The `"never-single-line"` and `"always-single-line"` options limit the check to calls written on one line.

## Examples

The examples use `"never"`.

**Incorrect**

```scss
.notice { transform: scale( 2 ); }
```

**Correct**

```scss
.notice { transform: scale(2); }
```

## Further Reading

* [stylelint - function-parentheses-space-inside](https://github.com/stylelint-stylistic/stylelint-stylistic/tree/main/lib/rules/function-parentheses-space-inside)
* [stylelint - The `scss` namespace](https://github.com/stylelint-stylistic/stylelint-stylistic/tree/main/lib/syntaxes/scss)
