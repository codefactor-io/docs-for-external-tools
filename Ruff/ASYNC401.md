Pattern: Prefer `pytest.RaisesGroup` over an exception group type

Issue: -

## Description

Checks for `ExceptionGroup` or `BaseExceptionGroup` passed as the expected
exception to `pytest.raises`, `pytest.RaisesExc`, or `pytest.mark.xfail`, or
as a nested group to `pytest.RaisesGroup`.

`pytest.raises(ExceptionGroup)` checks the group's type, but not the types
or number of exceptions it contains. A test can therefore pass even if the
group contains unexpected exceptions. Passing a group type to
`pytest.RaisesGroup` has the same problem for the nested group.

In pytest 8.4.0 and later, use `pytest.RaisesGroup` to specify the expected
exceptions and any nested groups.

### Known problems

`pytest.RaisesGroup` requires an exact number of expected exceptions. Tests
that allow an unspecified number can instead use `pytest.raises` and
validate the group's contents with a `check` callback or subsequent
assertions. This rule also reports those calls.

This rule does not check which version of pytest a project uses, so it also
reports calls in projects that use a version of pytest older than 8.4.0,
where `pytest.RaisesGroup` is not available.

## Examples

Example of **incorrect** code:

```python
import pytest

with pytest.raises(ExceptionGroup):
    raise ExceptionGroup("errors", [ValueError()])
```

Example of **correct** code:

```python
import pytest

with pytest.RaisesGroup(ValueError):
    raise ExceptionGroup("errors", [ValueError()])
```

## Further Reading

* [Ruff - pytest-raises-exception-group (ASYNC401)](https://docs.astral.sh/ruff/rules/pytest-raises-exception-group/)
* [Python documentation: Exception groups](https://docs.python.org/3/builtins/exceptions.html#exception-groups)
* [pytest documentation: `pytest.RaisesGroup`](https://docs.pytest.org/en/stable/reference/reference.html#pytest.RaisesGroup)
