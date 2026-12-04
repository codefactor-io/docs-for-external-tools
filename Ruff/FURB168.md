Pattern: Prefer `is` operator over `isinstance` to check if an object is `None`

Issue: -

## Description

Checks for uses of `isinstance` that check if an object is of type `None`.

There is only ever one instance of `None`, so it is more efficient and
readable to use the `is` operator to check if an object is `None`.

## Examples

Example of **incorrect** code:

```python
isinstance(obj, type(None))
```

Example of **correct** code:

```python
obj is None
```

## Further Reading

* [Ruff - isinstance-type-none (FURB168)](https://docs.astral.sh/ruff/rules/isinstance-type-none/)
* [Python documentation: `isinstance`](https://docs.python.org/3/library/functions.html#isinstance)
* [Python documentation: `None`](https://docs.python.org/3/library/constants.html#None)
* [Python documentation: `type`](https://docs.python.org/3/library/functions.html#type)
* [Python documentation: Identity comparisons](https://docs.python.org/3/reference/expressions.html#is-not)
