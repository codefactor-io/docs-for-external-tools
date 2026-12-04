Pattern: Use `list` or `list.copy` to create a copy of a list

Issue: -

## Description

Checks for `for` loops that append every item of an iterable to a list,
which can be replaced with a call to `list`.

When populating a list from an iterable with a `for` loop, prefer `list`
instead. The `list` call is more readable and more performant. For an
existing list, you can also use `list.copy` instead of `list`.

Using the below as an example, the `list`-based copy is ~2x faster on
Python 3.11.

Note that, as with all `perflint` rules, this is only intended as a
micro-optimization, and will have a negligible impact on performance in
most cases.

## Examples

Example of **incorrect** code:

```python
original = list(range(10000))
filtered = []
for i in original:
    filtered.append(i)
```

Example of **correct** code:

```python
original = list(range(10000))
filtered = list(original)
```

## Further Reading

* [Ruff - manual-list-copy (PERF402)](https://docs.astral.sh/ruff/rules/manual-list-copy/)
