Pattern: `enumerate` value is unused, use `for x in range(len(y))` instead

Issue: -

## Description

Checks for uses of `enumerate` that discard either the index or the value
when iterating over a sequence.

The built-in `enumerate` function is useful when you need both the index and
value of a sequence.

If you only need the index or values of a sequence, you should iterate over
`range(len(...))` or the sequence itself, respectively, instead. This is
more efficient and communicates the intent of the code more clearly.

### Known problems

This rule is prone to false negatives due to type inference limitations;
namely, it will only suggest a fix using the `len` builtin function if the
sequence passed to `enumerate` is an instantiated as a list, set, dict, or
tuple literal, or annotated as such with a type annotation.

The `len` builtin function is not defined for all object types (such as
generators), and so refactoring to use `len` over `enumerate` is not always
safe.

## Examples

Example of **incorrect** code:

```python
for index, _ in enumerate(sequence):
    print(index)

for _, value in enumerate(sequence):
    print(value)
```

Example of **correct** code:

```python
for index in range(len(sequence)):
    print(index)

for value in sequence:
    print(value)
```

## Further Reading

* [Ruff - unnecessary-enumerate (FURB148)](https://docs.astral.sh/ruff/rules/unnecessary-enumerate/)
* [Python documentation: `enumerate`](https://docs.python.org/3/library/functions.html#enumerate)
* [Python documentation: `range`](https://docs.python.org/3/library/stdtypes.html#range)
* [Python documentation: `len`](https://docs.python.org/3/library/functions.html#len)
