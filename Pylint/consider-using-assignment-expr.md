Pattern: Separate assignment before `if` condition

Issue: -

## Description

When an `if` condition immediately checks a newly assigned value, an assignment expression (`:=`) can keep the assignment and the check together. Use it when the combined condition is still easy to read.

This rule requires the `pylint.extensions.code_style` plugin and a target of Python 3.8 or later.

## Examples

Example of **incorrect** code:

```python
def print_title(data):
    title = data.get("title")
    if title:
        print(title)
```

Example of **correct** code:

```python
def print_title(data):
    if title := data.get("title"):
        print(title)
```

## Further Reading

* [Pylint - consider-using-assignment-expr](https://pylint.readthedocs.io/en/latest/user_guide/messages/refactor/consider-using-assignment-expr.html)
