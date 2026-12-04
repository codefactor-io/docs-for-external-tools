Pattern: Use of `metaclass=abc.ABCMeta` to define abstract base class

Issue: -

## Description

Checks for uses of `metaclass=abc.ABCMeta` to define abstract base classes
(ABCs).

Instead of `class C(metaclass=abc.ABCMeta): ...`, use `class C(ABC): ...`
to define an abstract base class. Inheriting from the `ABC` wrapper class
is semantically identical to setting `metaclass=abc.ABCMeta`, but more
succinct.

## Examples

Example of **incorrect** code:

```python
import abc


class C(metaclass=abc.ABCMeta):
    pass
```

Example of **correct** code:

```python
import abc


class C(abc.ABC):
    pass
```

## Further Reading

* [Ruff - meta-class-abc-meta (FURB180)](https://docs.astral.sh/ruff/rules/meta-class-abc-meta/)
* [Python documentation: `abc.ABC`](https://docs.python.org/3/library/abc.html#abc.ABC)
* [Python documentation: `abc.ABCMeta`](https://docs.python.org/3/library/abc.html#abc.ABCMeta)
