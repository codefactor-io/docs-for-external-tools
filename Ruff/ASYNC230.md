Pattern: Async functions should not open files with blocking methods like `open`

Issue: -

## Description

Checks that async functions do not open files with blocking methods like `open`.

Blocking an async function via a blocking call will block the entire
event loop, preventing it from executing other tasks while waiting for the
call to complete, negating the benefits of asynchronous programming.

Instead of making a blocking call, use an equivalent asynchronous library
or function.

## Examples

Example of **incorrect** code:

```python
async def foo():
    with open("bar.txt") as f:
        contents = f.read()
```

Example of **correct** code:

```python
import anyio


async def foo():
    async with await anyio.open_file("bar.txt") as f:
        contents = await f.read()
```

## Further Reading

* [Ruff - blocking-open-call-in-async-function (ASYNC230)](https://docs.astral.sh/ruff/rules/blocking-open-call-in-async-function/)
