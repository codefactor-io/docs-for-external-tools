Pattern: Use of hardcoded string charset

Issue: -

## Description

Checks for uses of hardcoded charsets, which are defined in Python string module.

Usage of named charsets from the standard library is more readable and less error-prone.

## Examples

```python
x = "0123456789"
y in "abcdefghijklmnopqrstuvwxyz"
```

Use instead
```python
import string

x = string.digits
y in string.ascii_lowercase
```

## Further Reading

* [Ruff - hardcoded-string-charset (FURB156)](https://docs.astral.sh/ruff/rules/hardcoded-string-charset/)
* [Python documentation: String constants](https://docs.python.org/3/library/string.html#string-constants)
