Pattern: Verbose expression in `Decimal` constructor

Issue: -

## Description

Checks for unnecessary string literal or float casts in `Decimal`
constructors.

The `Decimal` constructor accepts a variety of arguments, including
integers, floats, and strings. However, it's not necessary to cast
integer literals to strings when passing them to the `Decimal`.

Similarly, `Decimal` accepts `inf`, `-inf`, and `nan` as string literals,
so there's no need to wrap those values in a `float` call when passing
them to the `Decimal` constructor.

Prefer the more concise form of argument passing for `Decimal`
constructors, as it's more readable and idiomatic.

Note that this rule does not flag quoted float literals such as `Decimal("0.1")`, which will
produce a more precise `Decimal` value than the unquoted `Decimal(0.1)`.

## Examples

Example of **incorrect** code:

```python
from decimal import Decimal

Decimal("0")
Decimal(float("Infinity"))
```

Example of **correct** code:

```python
from decimal import Decimal

Decimal(0)
Decimal("Infinity")
```

## Further Reading

* [Ruff - verbose-decimal-constructor (FURB157)](https://docs.astral.sh/ruff/rules/verbose-decimal-constructor/)
* [Python documentation: `decimal`](https://docs.python.org/3/library/decimal.html)
