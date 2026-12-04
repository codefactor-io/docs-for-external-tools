Pattern: Unnecessary timezone replacement with zero offset

Issue: -

## Description

Checks for `datetime.fromisoformat()` calls
where the only argument is an inline replacement
of `Z` with a zero offset timezone.

On Python 3.11 and later, `datetime.fromisoformat()` can handle most [ISO 8601][iso-8601]
formats including ones affixed with `Z`, so such an operation is unnecessary.

More information on unsupported formats
can be found in [the official documentation][fromisoformat].

## Examples

Example of **incorrect** code:

```python
from datetime import datetime


date = "2025-01-01T00:00:00Z"

datetime.fromisoformat(date.replace("Z", "+00:00"))
datetime.fromisoformat(date[:-1] + "-00")
datetime.fromisoformat(date.strip("Z", "-0000"))
datetime.fromisoformat(date.rstrip("Z", "-00:00"))
```

Example of **correct** code:

```python
from datetime import datetime


date = "2025-01-01T00:00:00Z"

datetime.fromisoformat(date)
```

## Further Reading

* [Ruff - fromisoformat-replace-z (FURB162)](https://docs.astral.sh/ruff/rules/fromisoformat-replace-z/)

[iso-8601]: https://www.iso.org/obp/ui/#iso:std:iso:8601
[fromisoformat]: https://docs.python.org/3/library/datetime.html#datetime.date.fromisoformat
