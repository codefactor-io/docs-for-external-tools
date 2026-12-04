Pattern: Redundant log base

Issue: -

## Description

Checks for `math.log` calls with a redundant base.

The default base of `math.log` is `e`, so specifying it explicitly is
redundant.

Instead of passing 2 or 10 as the base, use `math.log2` or `math.log10`
respectively, as these dedicated variants are typically more accurate
than `math.log`.

## Examples

Example of **incorrect** code:

```python
import math

math.log(4, math.e)
math.log(4, 2)
math.log(4, 10)
```

Example of **correct** code:

```python
import math

math.log(4)
math.log2(4)
math.log10(4)
```

## Further Reading

* [Ruff - redundant-log-base (FURB163)](https://docs.astral.sh/ruff/rules/redundant-log-base/)
* [Python documentation: `math.log`](https://docs.python.org/3/library/math.html#math.log)
* [Python documentation: `math.log2`](https://docs.python.org/3/library/math.html#math.log2)
* [Python documentation: `math.log10`](https://docs.python.org/3/library/math.html#math.log10)
* [Python documentation: `math.e`](https://docs.python.org/3/library/math.html#math.e)
