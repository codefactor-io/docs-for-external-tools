Pattern: Async zero sleep

Issue: -

## Description

Checks for uses of `trio.sleep(0)` or `anyio.sleep(0)`.

`trio.sleep(0)` is equivalent to calling `trio.lowlevel.checkpoint()`.
However, the latter better conveys the intent of the code.

## Examples

Example of **incorrect** code:

```python
import trio


async def func():
    await trio.sleep(0)
```

Example of **correct** code:

```python
import trio.lowlevel


async def func():
    await trio.lowlevel.checkpoint()
```

## Further Reading

* [Ruff - async-zero-sleep (ASYNC115)](https://docs.astral.sh/ruff/rules/async-zero-sleep/)
