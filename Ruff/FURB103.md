Pattern: Manual path write

Issue: -

## Description

Checks for uses of `open` and `write` that can be replaced by `pathlib`
methods, like `Path.write_text` and `Path.write_bytes`.

When writing a single string to a file, it's simpler and more concise
to use `pathlib` methods like `Path.write_text` and `Path.write_bytes`
instead of `open` and `write` calls via `with` statements.

## Examples

Example of **incorrect** code:

```python
with open("file.txt", "w") as f:
    f.write("some text")
```

Example of **correct** code:

```python
from pathlib import Path

Path("file.txt").write_text("some text")
```

## Further Reading

* [Ruff - manual-path-write (FURB103)](https://docs.astral.sh/ruff/rules/manual-path-write/)
* [Python documentation: `Path.write_bytes`](https://docs.python.org/3/library/pathlib.html#pathlib.Path.write_bytes)
* [Python documentation: `Path.write_text`](https://docs.python.org/3/library/pathlib.html#pathlib.Path.write_text)
