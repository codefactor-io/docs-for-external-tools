Pattern: Replace ternary `if` expression with `or` operator

Issue: -

## Description

Checks for ternary `if` expressions that can be replaced with the `or`
operator.

Ternary `if` expressions are more verbose than `or` expressions while
providing the same functionality.

## Examples

Example of **incorrect** code:

```python
x, y = 1, 2

z = x if x else y
```

Example of **correct** code:

```python
x, y = 1, 2

z = x or y
```

## Further Reading

* [Ruff - if-expr-with-body-as-condition (FURB110)](https://docs.astral.sh/ruff/rules/if-expr-with-body-as-condition/)
