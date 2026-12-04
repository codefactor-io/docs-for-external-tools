Pattern: Long sleep not forever

Issue: -

## Description

Checks for uses of `trio.sleep()` or `anyio.sleep()` with a delay greater than 24 hours.

Calling `sleep()` with a delay greater than 24 hours is usually intended
to sleep indefinitely. Instead of using a large delay,
`trio.sleep_forever()` or `anyio.sleep_forever()` better conveys the intent.

## Examples

Example of **incorrect** code:

```python
import trio


async def func():
    await trio.sleep(86401)
```

Example of **correct** code:

```python
import trio


async def func():
    await trio.sleep_forever()
```

## Further Reading

* [Ruff - long-sleep-not-forever (ASYNC116)](https://docs.astral.sh/ruff/rules/long-sleep-not-forever/)
