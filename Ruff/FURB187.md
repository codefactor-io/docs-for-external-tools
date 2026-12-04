Pattern: List reverse copy

Issue: -

## Description

Checks for list reversals that can be performed in-place in lieu of
creating a new list.

When reversing a list, it's more efficient to use the in-place method
`.reverse()` instead of creating a new list, if the original list is
no longer needed.

## Examples

Example of **incorrect** code:

```python
l = [1, 2, 3]
l = reversed(l)

l = [1, 2, 3]
l = list(reversed(l))

l = [1, 2, 3]
l = l[::-1]
```

Example of **correct** code:

```python
l = [1, 2, 3]
l.reverse()
```

## Further Reading

* [Ruff - list-reverse-copy (FURB187)](https://docs.astral.sh/ruff/rules/list-reverse-copy/)
* [Python documentation: More on Lists](https://docs.python.org/3/tutorial/datastructures.html#more-on-lists)
