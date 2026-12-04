Pattern: Async functions should not call `time.sleep`

Issue: -

## Description

Checks that async functions do not call `time.sleep`.

Blocking an async function via a `time.sleep` call will block the entire
event loop, preventing it from executing other tasks while waiting for the
`time.sleep`, negating the benefits of asynchronous programming.

Instead of `time.sleep`, use `asyncio.sleep`.

## Examples

Example of **incorrect** code:

```python
import time


async def fetch():
    time.sleep(1)
```

Example of **correct** code:

```python
import asyncio


async def fetch():
    await asyncio.sleep(1)
```

## Further Reading

* [Ruff - blocking-sleep-in-async-function (ASYNC251)](https://docs.astral.sh/ruff/rules/blocking-sleep-in-async-function/)
