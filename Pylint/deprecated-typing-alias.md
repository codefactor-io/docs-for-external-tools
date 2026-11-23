Pattern: Use of deprecated `typing` alias

Issue: -

## Description

Aliases such as `typing.List` and `typing.Dict` are deprecated because the built-in types support type parameters in Python 3.9 and later. Use `list[str]` or `dict[str, int]` directly when targeting those versions.

This rule requires the `pylint.extensions.typing` plugin.

## Examples

Example of **incorrect** code:

```python
from typing import Dict

scores: Dict[str, int] = {}
```

Example of **correct** code:

```python
scores: dict[str, int] = {}
```

## Further Reading

* [Pylint - deprecated-typing-alias](https://pylint.readthedocs.io/en/latest/user_guide/messages/warning/deprecated-typing-alias.html)
