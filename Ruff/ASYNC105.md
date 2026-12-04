Pattern: Trio call not awaited

Issue: -

## Description

Checks for calls to trio functions that are not immediately awaited.

Many of the functions exposed by trio are asynchronous, and must be awaited
to take effect. Calling a trio function without an `await` can lead to
`RuntimeWarning` diagnostics and unexpected behaviour.

## Examples

Example of **incorrect** code:

```python
import trio


async def double_sleep(x):
    trio.sleep(2 * x)
```

Example of **correct** code:

```python
import trio


async def double_sleep(x):
    await trio.sleep(2 * x)
```

## Further Reading

* [Ruff - trio-call-not-awaited (ASYNC105)](https://docs.astral.sh/ruff/rules/trio-call-not-awaited/)
