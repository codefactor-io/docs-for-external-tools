Pattern: Manual path read

Issue: -

## Description

Checks for uses of `open` and `read` that can be replaced by `pathlib`
methods, like `Path.read_text` and `Path.read_bytes`.

When reading the entire contents of a file into a variable, it's simpler
and more concise to use `pathlib` methods like `Path.read_text` and
`Path.read_bytes` instead of `open` and `read` calls via `with` statements.

## Examples

Example of **incorrect** code:

```python
with open("file.txt") as f:
    contents = f.read()
```

Example of **correct** code:

```python
from pathlib import Path

contents = Path("file.txt").read_text()
```

## Further Reading

* [Ruff - manual-path-read (FURB101)](https://docs.astral.sh/ruff/rules/manual-path-read/)
* [Python documentation: `Path.read_bytes`](https://docs.python.org/3/library/pathlib.html#pathlib.Path.read_bytes)
* [Python documentation: `Path.read_text`](https://docs.python.org/3/library/pathlib.html#pathlib.Path.read_text)
