Pattern: Unnecessary from float

Issue: -

## Description

Checks for unnecessary `from_float` and `from_decimal` usages to construct
`Decimal` and `Fraction` instances.

Since Python 3.2, the `Fraction` and `Decimal` classes can be constructed
by passing float or decimal instances to the constructor directly. As such,
the use of `from_float` and `from_decimal` methods is unnecessary, and
should be avoided in favor of the more concise constructor syntax.

However, there are important behavioral differences between the `from_*` methods
and the constructors:
- The `from_*` methods validate their argument types and raise `TypeError` for invalid types
- The constructors accept broader argument types without validation
- The `from_*` methods have different parameter names than the constructors

## Examples

Example of **incorrect** code:

```python
from decimal import Decimal
from fractions import Fraction

Decimal.from_float(4.2)
Decimal.from_float(float("inf"))
Fraction.from_float(4.2)
Fraction.from_decimal(Decimal("4.2"))
```

Example of **correct** code:

```python
from decimal import Decimal
from fractions import Fraction

Decimal(4.2)
Decimal("inf")
Fraction(4.2)
Fraction(Decimal("4.2"))
```

## Further Reading

* [Ruff - unnecessary-from-float (FURB164)](https://docs.astral.sh/ruff/rules/unnecessary-from-float/)
* [Python documentation: `decimal`](https://docs.python.org/3/library/decimal.html)
* [Python documentation: `fractions`](https://docs.python.org/3/library/fractions.html)
