Pattern: Async busy wait

Issue: -

## Description

Checks for the use of an async sleep function in a `while` loop.

Busy-waiting for a condition in a loop forces a tradeoff between
efficiency and latency: shorter sleep times improve responsiveness
but waste more CPU cycles, while longer sleep times reduce CPU usage
but delay reaction to state changes.

Waiting on an `Event` object like `asyncio.Event`, `trio.Event`, or
`anyio.Event` eliminates this tradeoff, allowing immediate response
with minimal wasted CPU time.

## Examples

Example of **incorrect** code:

```python
import asyncio

DONE = False


async def func():
    while not DONE:
        await asyncio.sleep(1)
```

Example of **correct** code:

```python
import asyncio

DONE = asyncio.Event()


async def func():
    await DONE.wait()
```

## Further Reading

* [Ruff - async-busy-wait (ASYNC110)](https://docs.astral.sh/ruff/rules/async-busy-wait/)
* [`asyncio` events](https://docs.python.org/3/library/asyncio-sync.html#asyncio.Event)
* [`anyio` events](https://anyio.readthedocs.io/en/latest/api.html#anyio.Event)
* [`trio` events](https://trio.readthedocs.io/en/latest/reference-core.html#trio.Event)
