Pattern: Cancel scope no checkpoint

Issue: -

## Description

Checks for timeout context managers which do not contain a checkpoint.

For the purposes of this check, `yield` is considered a checkpoint,
since checkpoints may occur in the caller to which we yield.

Some asynchronous context managers, such as `asyncio.timeout` and
`trio.move_on_after`, have no effect unless they contain a checkpoint.
The use of such context managers without an `await`, `async with` or
`async for` statement is likely a mistake.

## Examples

Example of **incorrect** code:

```python
import asyncio


async def func():
    async with asyncio.timeout(2):
        do_something()
```

Example of **correct** code:

```python
import asyncio


async def func():
    async with asyncio.timeout(2):
        do_something()
        await awaitable()
```

## Further Reading

* [Ruff - cancel-scope-no-checkpoint (ASYNC100)](https://docs.astral.sh/ruff/rules/cancel-scope-no-checkpoint/)
* [`asyncio` timeouts](https://docs.python.org/3/library/asyncio-task.html#timeouts)
* [`anyio` timeouts](https://anyio.readthedocs.io/en/stable/cancellation.html)
* [`trio` timeouts](https://trio.readthedocs.io/en/stable/reference-core.html#cancellation-and-timeouts)
