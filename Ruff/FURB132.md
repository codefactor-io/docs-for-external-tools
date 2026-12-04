Pattern: Check and remove from set

Issue: -

## Description

Checks for uses of `set.remove` that can be replaced with `set.discard`.

If an element should be removed from a set if it is present, it is more
succinct and idiomatic to use `discard`.

### Known problems

This rule is prone to false negatives due to type inference limitations,
as it will only detect sets that are instantiated as literals or annotated
with a type annotation.

## Examples

Example of **incorrect** code:

```python
nums = {123, 456}

if 123 in nums:
    nums.remove(123)
```

Example of **correct** code:

```python
nums = {123, 456}

nums.discard(123)
```

## Further Reading

* [Ruff - check-and-remove-from-set (FURB132)](https://docs.astral.sh/ruff/rules/check-and-remove-from-set/)
* [Python documentation: `set.discard()`](https://docs.python.org/3/library/stdtypes.html#set.discard)
