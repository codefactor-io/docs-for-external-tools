Pattern: Blocking path call in async function

Issue: -

## Description

Checks that async functions do not call blocking `os.path` functions or
`pathlib.Path` methods.

Calling some `os.path` functions or `pathlib.Path` methods in an async function
will block the entire event loop, preventing it from executing other tasks while
waiting for the operation. This negates the benefits of asynchronous programming.

Instead, run blocking path operations in a separate thread, or use an API that
provides asynchronous path operations, such as `aiofiles.os.path`, `anyio.Path`,
or `trio.Path`.

## Examples

```python
import os


async def func():
    path = "my_file.txt"
    file_exists = os.path.exists(path)
```

On Python 3.9 and later, use instead:
```python
import asyncio
import os


async def func():
    path = "my_file.txt"
    file_exists = await asyncio.to_thread(os.path.exists, path)
```

On earlier Python versions, use `loop.run_in_executor()`.

Or, use an asynchronous path API:
```python
import trio


async def func():
    path = trio.Path("my_file.txt")
    file_exists = await path.exists()
```

Purely computational path operations, such as `os.path.join()` and
`pathlib.Path.with_suffix()`, are not flagged.

## Further Reading

* [Ruff - blocking-path-method-in-async-function (ASYNC240)](https://docs.astral.sh/ruff/rules/blocking-path-method-in-async-function/)
* [Python documentation: `asyncio.to_thread`](https://docs.python.org/3/library/asyncio-task.html#asyncio.to_thread)
* [Python documentation: `loop.run_in_executor`](https://docs.python.org/3/library/asyncio-eventloop.html#asyncio.loop.run_in_executor)
* [aiofiles documentation: `aiofiles.os`](https://github.com/Tinche/aiofiles#usage)
* [AnyIO documentation: `anyio.Path`](https://anyio.readthedocs.io/en/stable/api.html#anyio.Path)
* [Trio documentation: `trio.Path`](https://trio.readthedocs.io/en/stable/reference-io.html#trio.Path)
