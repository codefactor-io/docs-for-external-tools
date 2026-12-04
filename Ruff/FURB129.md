Pattern: Instead of calling `readlines()`, iterate over file object directly

Issue: -

## Description

Checks for uses of `readlines()` when iterating over a file line-by-line.

Rather than iterating over all lines in a file by calling `readlines()`,
it's more convenient and performant to iterate over the file object
directly.

## Examples

Example of **incorrect** code:

```python
with open("file.txt") as fp:
    for line in fp.readlines():
        ...
```

Example of **correct** code:

```python
with open("file.txt") as fp:
    for line in fp:
        ...
```

## Further Reading

* [Ruff - readlines-in-for (FURB129)](https://docs.astral.sh/ruff/rules/readlines-in-for/)
* [Python documentation: `io.IOBase.readlines`](https://docs.python.org/3/library/io.html#io.IOBase.readlines)
