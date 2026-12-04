Pattern: Type none comparison

Issue: -

## Description

Checks for uses of `type` that compare the type of an object to the type of `None`.

There is only ever one instance of `None`, so it is more efficient and
readable to use the `is` operator to check if an object is `None`.

## Examples

Example of **incorrect** code:

```python
type(obj) is type(None)
```

Example of **correct** code:

```python
obj is None
```

## Further Reading

* [Ruff - type-none-comparison (FURB169)](https://docs.astral.sh/ruff/rules/type-none-comparison/)
* [Python documentation: `isinstance`](https://docs.python.org/3/library/functions.html#isinstance)
* [Python documentation: `None`](https://docs.python.org/3/library/constants.html#None)
* [Python documentation: `type`](https://docs.python.org/3/library/functions.html#type)
* [Python documentation: Identity comparisons](https://docs.python.org/3/reference/expressions.html#is-not)
