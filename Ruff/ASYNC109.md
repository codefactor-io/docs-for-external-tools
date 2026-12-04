Pattern: Async function definition with a `timeout` parameter

Issue: -

## Description

Checks for `async` function definitions with `timeout` parameters.

Rather than implementing asynchronous timeout behavior manually, prefer
built-in timeout functionality, such as `asyncio.timeout`, `trio.fail_after`,
or `anyio.move_on_after`, among others.

This rule is highly opinionated to enforce a design pattern
called ["structured concurrency"] that allows for
`async` functions to be oblivious to timeouts,
instead letting callers to handle the logic with a context manager.

## Examples

Example of **incorrect** code:

```python
async def long_running_task(timeout): ...


async def main():
    await long_running_task(timeout=2)
```

Example of **correct** code:

```python
async def long_running_task(): ...


async def main():
    async with asyncio.timeout(2):
        await long_running_task()
```

## Further Reading

* [Ruff - async-function-with-timeout (ASYNC109)](https://docs.astral.sh/ruff/rules/async-function-with-timeout/)
* [`asyncio` timeouts](https://docs.python.org/3/library/asyncio-task.html#timeouts)
* [`anyio` timeouts](https://anyio.readthedocs.io/en/stable/cancellation.html)
* [`trio` timeouts](https://trio.readthedocs.io/en/stable/reference-core.html#cancellation-and-timeouts)

["structured concurrency"]: https://vorpus.org/blog/some-thoughts-on-asynchronous-api-design-in-a-post-asyncawait-world/#timeouts-and-cancellation
[override]: https://docs.python.org/3/library/typing.html#typing.override
