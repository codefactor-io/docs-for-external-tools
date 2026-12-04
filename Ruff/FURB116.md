Pattern: Sliced integer base conversion

Issue: -

## Description

Checks for uses of `bin(...)[2:]` (or `hex`, or `oct`) to convert
an integer into a string.

When converting an integer to a baseless binary, hexadecimal, or octal
string, using f-strings is more concise and readable than using the
`bin`, `hex`, or `oct` functions followed by a slice.

## Examples

Example of **incorrect** code:

```python
print(bin(1337)[2:])
```

Example of **correct** code:

```python
print(f"{1337:b}")
```

## Further Reading

* [Ruff - sliced-integer-base-conversion (FURB116)](https://docs.astral.sh/ruff/rules/sliced-integer-base-conversion/)
