Pattern: Prefer `copy` method over slicing

Issue: -

## Description

Checks for unbounded slice expressions to copy a list.

The `list.copy` method is more readable and consistent with copying other
types.

### Known problems

This rule is prone to false negatives due to type inference limitations,
as it will only detect lists that are instantiated as literals or annotated
with a type annotation.

## Examples

Example of **incorrect** code:

```python
a = [1, 2, 3]
b = a[:]
```

Example of **correct** code:

```python
a = [1, 2, 3]
b = a.copy()
```

## Further Reading

* [Ruff - slice-copy (FURB145)](https://docs.astral.sh/ruff/rules/slice-copy/)
* [Python documentation: Mutable Sequence Types](https://docs.python.org/3/library/stdtypes.html#mutable-sequence-types)
