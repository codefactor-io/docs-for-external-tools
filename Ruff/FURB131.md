Pattern: Prefer `clear` over deleting a full slice

Issue: -

## Description

Checks for `del` statements that delete the entire slice of a list.

It is faster and more succinct to remove all items via the `clear()`
method.

### Known problems

This rule is prone to false negatives due to type inference limitations,
as it will only detect lists that are instantiated as literals or annotated
with a type annotation.

## Examples

Example of **incorrect** code:

```python
nums = [1, 2, 3]

del nums[:]
```

Example of **correct** code:

```python
nums = [1, 2, 3]

nums.clear()
```

## Further Reading

* [Ruff - delete-full-slice (FURB131)](https://docs.astral.sh/ruff/rules/delete-full-slice/)
* [Python documentation: Mutable Sequence Types](https://docs.python.org/3/library/stdtypes.html#typesseq-mutable)
* [Python documentation: `list.clear()`](https://docs.python.org/3/library/stdtypes.html#sequence.clear)
