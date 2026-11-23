Pattern: Use of list literal for iteration

Issue: -

## Description

A loop or comprehension iterates over a list literal without needing a mutable list. Use a tuple literal to show that the sequence itself does not change. This is a style preference, not a performance requirement.

This rule requires the `pylint.extensions.code_style` plugin.

## Examples

Example of **incorrect** code:

```python
for status in ["pending", "complete"]:
    print(status)
```

Example of **correct** code:

```python
for status in ("pending", "complete"):
    print(status)
```

## Further Reading

* [Pylint - consider-using-tuple](https://pylint.readthedocs.io/en/latest/user_guide/messages/refactor/consider-using-tuple.html)
