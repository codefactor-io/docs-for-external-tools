Pattern: Async functions should not call blocking HTTP methods

Issue: -

## Description

Checks that async functions do not contain blocking HTTP calls.

Blocking an async function via a blocking HTTP call will block the entire
event loop, preventing it from executing other tasks while waiting for the
HTTP response, negating the benefits of asynchronous programming.

Instead of making a blocking HTTP call, use an asynchronous HTTP client
library such as `aiohttp` or `httpx`.

## Examples

Example of **incorrect** code:

```python
import urllib


async def fetch():
    urllib.request.urlopen("https://example.com/foo/bar").read()
```

Example of **correct** code:

```python
import aiohttp


async def fetch():
    async with aiohttp.ClientSession() as session:
        async with session.get("https://example.com/foo/bar") as resp:
            ...
```

## Further Reading

* [Ruff - blocking-http-call-in-async-function (ASYNC210)](https://docs.astral.sh/ruff/rules/blocking-http-call-in-async-function/)
