Pattern: Blocking http call httpx in async function

Issue: -

## Description

Checks that async functions do not use blocking httpx clients.

Blocking an async function via a blocking HTTP call will block the entire
event loop, preventing it from executing other tasks while waiting for the
HTTP response, negating the benefits of asynchronous programming.

Instead of using the blocking `httpx` client, use the asynchronous client.

## Examples

Example of **incorrect** code:

```python
import httpx


async def fetch():
    client = httpx.Client()
    response = client.get(...)
```

Example of **correct** code:

```python
import httpx


async def fetch():
    async with httpx.AsyncClient() as client:
        response = await client.get(...)
```

## Further Reading

* [Ruff - blocking-http-call-httpx-in-async-function (ASYNC212)](https://docs.astral.sh/ruff/rules/blocking-http-call-httpx-in-async-function/)
