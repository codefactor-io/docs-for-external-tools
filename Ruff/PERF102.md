Pattern: Incorrect dict iterator

Issue: -

## Description

Checks for uses of `dict.items()` that discard either the key or the value
when iterating over the dictionary.

If you only need the keys or values of a dictionary, you should use
`dict.keys()` or `dict.values()` respectively, instead of `dict.items()`.
These specialized methods are more efficient than `dict.items()`, as they
avoid allocating tuples for every item in the dictionary. They also
communicate the intent of the code more clearly.

Note that, as with all `perflint` rules, this is only intended as a
micro-optimization, and will have a negligible impact on performance in
most cases.

## Examples

Example of **incorrect** code:

```python
obj = {"a": 1, "b": 2}
for key, _value in obj.items():
    print(key)

for _key, value in obj.items():
    print(value)
```

Example of **correct** code:

```python
obj = {"a": 1, "b": 2}
for key in obj.keys():
    print(key)

for value in obj.values():
    print(value)
```

## Further Reading

* [Ruff - incorrect-dict-iterator (PERF102)](https://docs.astral.sh/ruff/rules/incorrect-dict-iterator/)
