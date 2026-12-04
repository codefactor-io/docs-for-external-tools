Pattern: Reimplemented operator

Issue: -

## Description

Checks for lambda expressions and function definitions that can be replaced with a function from
the `operator` module.

The `operator` module provides functions that implement the same functionality as the
corresponding operators. For example, `operator.add` is often equivalent to `lambda x, y: x + y`.
Using the functions from the `operator` module is more concise and communicates the intent of
the code more clearly.

## Examples

Example of **incorrect** code:

```python
import functools

nums = [1, 2, 3]
total = functools.reduce(lambda x, y: x + y, nums)
```

Example of **correct** code:

```python
import functools
import operator

nums = [1, 2, 3]
total = functools.reduce(operator.add, nums)
```

## Further Reading

* [Ruff - reimplemented-operator (FURB118)](https://docs.astral.sh/ruff/rules/reimplemented-operator/)

[descriptors]: https://docs.python.org/3/howto/descriptor.html
