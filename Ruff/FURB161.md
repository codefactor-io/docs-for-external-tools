Pattern: Bit count

Issue: -

## Description

Checks for uses of `bin(...).count("1")` to perform a population count.

In Python 3.10, a `bit_count()` method was added to the `int` class,
which is more concise and efficient than converting to a binary
representation via `bin(...)`.

## Examples

Example of **incorrect** code:

```python
x = bin(123).count("1")
y = bin(0b1111011).count("1")
```

Example of **correct** code:

```python
x = (123).bit_count()
y = 0b1111011.bit_count()
```

## Options

- [`target-version`](https://docs.astral.sh/ruff/settings/#target-version)

## Further Reading

* [Ruff - bit-count (FURB161)](https://docs.astral.sh/ruff/rules/bit-count/)
* [Python documentation:`int.bit_count`](https://docs.python.org/3/library/stdtypes.html#int.bit_count)
