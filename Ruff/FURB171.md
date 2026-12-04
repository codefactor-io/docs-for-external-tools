Pattern: Membership test against single-item container

Issue: -

## Description

Checks for membership tests against single-item containers.

Performing a membership test against a container (like a `list` or `set`)
with a single item is less readable and less efficient than comparing
against the item directly.

## Examples

Example of **incorrect** code:

```python
1 in [1]
```

Example of **correct** code:

```python
1 == 1
```

## Further Reading

* [Ruff - single-item-membership-test (FURB171)](https://docs.astral.sh/ruff/rules/single-item-membership-test/)
* [Python documentation: Comparisons](https://docs.python.org/3/reference/expressions.html#comparisons)
* [Python documentation: Membership test operations](https://docs.python.org/3/reference/expressions.html#membership-test-operations)
