Pattern: If expr min max

Issue: -

## Description

Checks for `if` expressions that can be replaced with `min()` or `max()`
calls.

An `if` expression that selects the lesser or greater of two
sub-expressions can be replaced with a `min()` or `max()` call
respectively. When possible, prefer `min()` and `max()`, as they're more
concise and readable than the equivalent `if` expression.

## Examples

Example of **incorrect** code:

```python
score1, score2 = 4, 5

highest_score = score1 if score1 > score2 else score2
```

Example of **correct** code:

```python
score1, score2 = 4, 5

highest_score = max(score2, score1)
```

## Further Reading

* [Ruff - if-expr-min-max (FURB136)](https://docs.astral.sh/ruff/rules/if-expr-min-max/)
* [Python documentation: `min`](https://docs.python.org/3/library/functions.html#min)
* [Python documentation: `max`](https://docs.python.org/3/library/functions.html#max)
