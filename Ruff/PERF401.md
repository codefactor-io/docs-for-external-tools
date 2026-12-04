Pattern: Manual list comprehension

Issue: -

## Description

Checks for `for` loops that can be replaced by a list comprehension.

When creating a transformed list from an existing list using a for-loop,
prefer a list comprehension. List comprehensions are more readable and
more performant.

Using the below as an example, the list comprehension is ~10% faster on
Python 3.11, and ~25% faster on Python 3.10.

Note that, as with all `perflint` rules, this is only intended as a
micro-optimization, and will have a negligible impact on performance in
most cases.

## Examples

Example of **incorrect** code:

```python
original = list(range(10000))
filtered = []
for i in original:
    if i % 2:
        filtered.append(i)
```

Example of **correct** code:

```python
original = list(range(10000))
filtered = [x for x in original if x % 2]
```

If you're appending to an existing list, use the `extend` method instead:
```python
original = list(range(10000))
filtered.extend(x for x in original if x % 2)
```

## Further Reading

* [Ruff - manual-list-comprehension (PERF401)](https://docs.astral.sh/ruff/rules/manual-list-comprehension/)
