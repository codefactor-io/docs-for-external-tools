Pattern: Prefer `str.removeprefix()` over conditionally replacing with slice

Issue: -

## Description

Checks for code that could be written more idiomatically using
[`str.removeprefix()`](https://docs.python.org/3/library/stdtypes.html#str.removeprefix)
or [`str.removesuffix()`](https://docs.python.org/3/library/stdtypes.html#str.removesuffix).

Specifically, the rule flags code that conditionally removes a prefix or suffix
using a slice operation following an `if` test that uses `str.startswith()` or `str.endswith()`.

The rule is only applied if your project targets Python 3.9 or later.

The methods [`str.removeprefix()`](https://docs.python.org/3/library/stdtypes.html#str.removeprefix)
and [`str.removesuffix()`](https://docs.python.org/3/library/stdtypes.html#str.removesuffix),
introduced in Python 3.9, have the same behavior while being more readable and efficient.

## Examples

Example of **incorrect** code:

```python
def example(filename: str, text: str):
    filename = filename[:-4] if filename.endswith(".txt") else filename

    if text.startswith("pre"):
        text = text[3:]
```

Example of **correct** code:

```python
def example(filename: str, text: str):
    filename = filename.removesuffix(".txt")
    text = text.removeprefix("pre")
```

## Further Reading

* [Ruff - slice-to-remove-prefix-or-suffix (FURB188)](https://docs.astral.sh/ruff/rules/slice-to-remove-prefix-or-suffix/)
