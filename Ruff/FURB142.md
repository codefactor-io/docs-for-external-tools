Pattern: For loop set mutations

Issue: -

## Description

Checks for code that updates a set with the contents of an iterable by
using a `for` loop to call `.add()` or `.discard()` on each element
separately.

When adding or removing a batch of elements to or from a set, it's more
idiomatic to use a single method call rather than adding or removing
elements one by one.

## Examples

Example of **incorrect** code:

```python
s = set()

for x in (1, 2, 3):
    s.add(x)

for x in (1, 2, 3):
    s.discard(x)
```

Example of **correct** code:

```python
s = set()

s.update((1, 2, 3))
s.difference_update((1, 2, 3))
```

## Further Reading

* [Ruff - for-loop-set-mutations (FURB142)](https://docs.astral.sh/ruff/rules/for-loop-set-mutations/)
* [Python documentation: `set`](https://docs.python.org/3/library/stdtypes.html#set)
