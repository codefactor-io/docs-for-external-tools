Pattern: Prefer `min` over `sorted()` to compute the minimum value in a sequence

Issue: -

## Description

Checks for uses of `sorted()` to retrieve the minimum or maximum value in
a sequence.

Using `sorted()` to compute the minimum or maximum value in a sequence is
inefficient and less readable than using `min()` or `max()` directly.

## Examples

Example of **incorrect** code:

```python
nums = [3, 1, 4, 1, 5]
lowest = sorted(nums)[0]
highest = sorted(nums)[-1]
highest = sorted(nums, reverse=True)[0]
```

Example of **correct** code:

```python
nums = [3, 1, 4, 1, 5]
lowest = min(nums)
highest = max(nums)
```

## Further Reading

* [Ruff - sorted-min-max (FURB192)](https://docs.astral.sh/ruff/rules/sorted-min-max/)
* [Python documentation: `min`](https://docs.python.org/3/library/functions.html#min)
* [Python documentation: `max`](https://docs.python.org/3/library/functions.html#max)
