Pattern: Regex flag alias

Issue: -

## Description

Checks for the use of shorthand aliases for regular expression flags
(e.g., `re.I` instead of `re.IGNORECASE`).

The regular expression module provides descriptive names for each flag,
along with single-letter aliases. Prefer the descriptive names, as they
are more readable and self-documenting.

## Examples

Example of **incorrect** code:

```python
import re

if re.search("^hello", "hello world", re.I):
    ...
```

Example of **correct** code:

```python
import re

if re.search("^hello", "hello world", re.IGNORECASE):
    ...
```

## Further Reading

* [Ruff - regex-flag-alias (FURB167)](https://docs.astral.sh/ruff/rules/regex-flag-alias/)
