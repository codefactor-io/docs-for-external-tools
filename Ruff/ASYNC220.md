Pattern: Async functions should not create subprocesses with blocking methods

Issue: -

## Description

Checks that async functions do not create subprocesses with blocking methods.

Blocking an async function via a blocking call will block the entire
event loop, preventing it from executing other tasks while waiting for the
call to complete, negating the benefits of asynchronous programming.

Instead of making a blocking call, use an equivalent asynchronous library
or function, like [`trio.run_process()`](https://trio.readthedocs.io/en/stable/reference-io.html#trio.run_process)
or [`anyio.run_process()`](https://anyio.readthedocs.io/en/latest/api.html#anyio.run_process).

## Examples

Example of **incorrect** code:

```python
import os


async def foo():
    os.popen(cmd)
```

Example of **correct** code:

```python
import asyncio


async def foo():
    asyncio.create_subprocess_shell(cmd)
```

## Further Reading

* [Ruff - create-subprocess-in-async-function (ASYNC220)](https://docs.astral.sh/ruff/rules/create-subprocess-in-async-function/)
