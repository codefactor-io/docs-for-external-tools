Pattern: Int on sliced str

Issue: -

## Description

Checks for uses of `int` with an explicit base in which a string expression
is stripped of its leading prefix (i.e., `0b`, `0o`, or `0x`).

Given an integer string with a prefix (e.g., `0xABC`), Python can automatically
determine the base of the integer by the prefix without needing to specify
it explicitly.

Instead of `int(num[2:], 16)`, use `int(num, 0)`, which will automatically
deduce the base based on the prefix.

## Examples

Example of **incorrect** code:

```python
num = "0xABC"

if num.startswith("0b"):
    i = int(num[2:], 2)
elif num.startswith("0o"):
    i = int(num[2:], 8)
elif num.startswith("0x"):
    i = int(num[2:], 16)

print(i)
```

Example of **correct** code:

```python
num = "0xABC"

i = int(num, 0)

print(i)
```

## Further Reading

* [Ruff - int-on-sliced-str (FURB166)](https://docs.astral.sh/ruff/rules/int-on-sliced-str/)
* [Python documentation: `int`](https://docs.python.org/3/library/functions.html#int)
