Pattern: Prefer `Path.cwd()` over `Path().resolve()` for current-directory lookups

Issue: -

## Description

Checks for current-directory lookups using `Path().resolve()`.

When looking up the current directory, prefer `Path.cwd()` over
`Path().resolve()`, as `Path.cwd()` is more explicit in its intent.

## Examples

Example of **incorrect** code:

```python
from pathlib import Path

cwd = Path().resolve()
```

Example of **correct** code:

```python
from pathlib import Path

cwd = Path.cwd()
```

## Further Reading

* [Ruff - implicit-cwd (FURB177)](https://docs.astral.sh/ruff/rules/implicit-cwd/)
* [Python documentation: `Path.cwd`](https://docs.python.org/3/library/pathlib.html#pathlib.Path.cwd)
