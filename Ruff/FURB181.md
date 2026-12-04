Pattern: Use of hashlib's `.digest().hex()`

Issue: -

## Description

Checks for the use of `.digest().hex()` on a hashlib hash, like `sha512`.

When generating a hex digest from a hash, it's preferable to use the
`.hexdigest()` method, rather than calling `.digest()` and then `.hex()`,
as the former is more concise and readable.

## Examples

Example of **incorrect** code:

```python
from hashlib import sha512

hashed = sha512(b"some data").digest().hex()
```

Example of **correct** code:

```python
from hashlib import sha512

hashed = sha512(b"some data").hexdigest()
```

## Further Reading

* [Ruff - hashlib-digest-hex (FURB181)](https://docs.astral.sh/ruff/rules/hashlib-digest-hex/)
* [Python documentation: `hashlib`](https://docs.python.org/3/library/hashlib.html)
