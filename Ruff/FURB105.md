Pattern: Unnecessary empty string passed to `print`

Issue: -

## Description

Checks for `print` calls with unnecessary empty strings as positional
arguments and unnecessary `sep` keyword arguments.

Prefer calling `print` without any positional arguments, which is
equivalent and more concise.

Similarly, when printing one or fewer items, the `sep` keyword argument,
(used to define the string that separates the `print` arguments) can be
omitted, as it's redundant when there are no items to separate.

## Examples

Example of **incorrect** code:

```python
print("")
```

Example of **correct** code:

```python
print()
```

## Further Reading

* [Ruff - print-empty-string (FURB105)](https://docs.astral.sh/ruff/rules/print-empty-string/)
* [Python documentation: `print`](https://docs.python.org/3/library/functions.html#print)
