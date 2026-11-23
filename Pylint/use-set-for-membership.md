Pattern: Use of list or tuple for membership test

Issue: -

## Description

A membership test such as `value in [1, 2, 3]` checks the sequence one item at a time. When the values are hashable and the collection is only used for membership, use a set literal for a direct lookup.

This rule requires the `pylint.extensions.set_membership` plugin.

## Examples

Example of **incorrect** code:

```python
def is_weekend(day):
    return day in ["Saturday", "Sunday"]
```

Example of **correct** code:

```python
def is_weekend(day):
    return day in {"Saturday", "Sunday"}
```

## Further Reading

* [Pylint - use-set-for-membership](https://pylint.readthedocs.io/en/latest/user_guide/messages/refactor/use-set-for-membership.html)
