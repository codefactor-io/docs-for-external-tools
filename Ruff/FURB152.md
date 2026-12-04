Pattern: Hardcoded math constant

Issue: -

## Description

Checks for literals that are similar to constants in `math` module.

Hard-coding mathematical constants like π increases code duplication,
reduces readability, and may lead to a lack of precision.

## Examples

Example of **incorrect** code:

```python
A = 3.141592 * r**2
```

Example of **correct** code:

```python
A = math.pi * r**2
```

## Further Reading

* [Ruff - hardcoded-math-constant (FURB152)](https://docs.astral.sh/ruff/rules/hardcoded-math-constant/)
* [Python documentation: `math` constants](https://docs.python.org/3/library/math.html#constants)
