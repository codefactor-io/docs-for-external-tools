Pattern: For loop writes

Issue: -

## Description

Checks for the use of `IOBase.write` in a for loop.

When writing a batch of elements, it's more idiomatic to use a single method call to
`IOBase.writelines`, rather than write elements one by one.

## Examples

Example of **incorrect** code:

```python
from pathlib import Path

with Path("file").open("w") as f:
    for line in lines:
        f.write(line)

with Path("file").open("wb") as f_b:
    for line_b in lines_b:
        f_b.write(line_b.encode())
```

Example of **correct** code:

```python
from pathlib import Path

with Path("file").open("w") as f:
    f.writelines(lines)

with Path("file").open("wb") as f_b:
    f_b.writelines(line_b.encode() for line_b in lines_b)
```

## Further Reading

* [Ruff - for-loop-writes (FURB122)](https://docs.astral.sh/ruff/rules/for-loop-writes/)
* [Python documentation: `io.IOBase.writelines`](https://docs.python.org/3/library/io.html#io.IOBase.writelines)
