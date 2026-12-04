Pattern: Blocking call to `input()` in async context

Issue: -

## Description

Checks that async functions do not contain blocking usage of input from user.

Blocking an async function via a blocking input call will block the entire
event loop, preventing it from executing other tasks while waiting for user
input, negating the benefits of asynchronous programming.

Instead of making a blocking input call directly, wrap the input call in
an executor to execute the blocking call on another thread.

## Examples

Example of **incorrect** code:

```python
async def foo():
    username = input("Username:")
```

Example of **correct** code:

```python
import asyncio


async def foo():
    loop = asyncio.get_running_loop()
    username = await loop.run_in_executor(None, input, "Username:")
```

## Further Reading

* [Ruff - blocking-input-in-async-function (ASYNC250)](https://docs.astral.sh/ruff/rules/blocking-input-in-async-function/)
