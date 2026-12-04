Pattern: Subclass builtin

Issue: -

## Description

Checks for subclasses of `dict`, `list` or `str`.

Built-in types don't consistently use their own dunder methods. For example,
`dict.__init__` and `dict.update()` bypass `__setitem__`, making inheritance unreliable.

Use the `UserDict`, `UserList`, and `UserString` objects from the `collections` module
instead.

This rule does not apply to stub files, which should faithfully represent the runtime
implementation and may be out of the author's control.

## Examples

Example of **incorrect** code:

```python
class UppercaseDict(dict):
    def __setitem__(self, key, value):
        super().__setitem__(key.upper(), value)


d = UppercaseDict({"a": 1, "b": 2})  # Bypasses __setitem__
print(d)  # {'a': 1, 'b': 2}
```

Example of **correct** code:

```python
from collections import UserDict


class UppercaseDict(UserDict):
    def __setitem__(self, key, value):
        super().__setitem__(key.upper(), value)


d = UppercaseDict({"a": 1, "b": 2})  # Uses __setitem__
print(d)  # {'A': 1, 'B': 2}
```

## Further Reading

* [Ruff - subclass-builtin (FURB189)](https://docs.astral.sh/ruff/rules/subclass-builtin/)
* [Python documentation: `collections`](https://docs.python.org/3/library/collections.html)
