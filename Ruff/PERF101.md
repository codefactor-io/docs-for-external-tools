Pattern: Do not cast an iterable to `list` before iterating over it

Issue: -

## Description

Checks for explicit casts to `list` on for-loop iterables.

Using a `list()` call to eagerly iterate over an already-iterable type
(like a tuple, list, or set) is inefficient, as it forces Python to create
a new list unnecessarily.

Removing the `list()` call will not change the behavior of the code, but
may improve performance.

Note that, as with all `perflint` rules, this is only intended as a
micro-optimization, and will have a negligible impact on performance in
most cases.

## Examples

Example of **incorrect** code:

```python
items = (1, 2, 3)
for i in list(items):
    print(i)
```

Example of **correct** code:

```python
items = (1, 2, 3)
for i in items:
    print(i)
```

## Further Reading

* [Ruff - unnecessary-list-cast (PERF101)](https://docs.astral.sh/ruff/rules/unnecessary-list-cast/)
