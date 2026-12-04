Pattern: Use `itertools.starmap` instead of the generator

Issue: -

## Description

Checks for generator expressions, list and set comprehensions that can
be replaced with `itertools.starmap`.

When unpacking values from iterators to pass them directly to
a function, prefer `itertools.starmap`.

Using `itertools.starmap` is more concise and readable. Furthermore, it is
more efficient than generator expressions, and in some versions of Python,
it is more efficient than comprehensions.

### Known problems

Since Python 3.12, `itertools.starmap` is less efficient than
comprehensions ([#7771]). This is due to [PEP 709], which made
comprehensions faster.

## Examples

Example of **incorrect** code:

```python
all(predicate(a, b) for a, b in some_iterable)
```

Example of **correct** code:

```python
from itertools import starmap


all(starmap(predicate, some_iterable))
```

## Further Reading

* [Ruff - reimplemented-starmap (FURB140)](https://docs.astral.sh/ruff/rules/reimplemented-starmap/)
* [Python documentation: `itertools.starmap`](https://docs.python.org/3/library/itertools.html#itertools.starmap)

[PEP 709]: https://peps.python.org/pep-0709/
[#7771]: https://github.com/astral-sh/ruff/issues/7771
