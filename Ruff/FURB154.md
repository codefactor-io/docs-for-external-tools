Pattern: Consecutive global or nonlocal statements

Issue: -

## Description

Checks for consecutive `global` (or `nonlocal`) statements.

The `global` and `nonlocal` keywords accepts multiple comma-separated names.
Instead of using multiple `global` (or `nonlocal`) statements for separate
variables, you can use a single statement to declare multiple variables at
once.

## Examples

Example of **incorrect** code:

```python
def func():
    global x
    global y

    print(x, y)
```

Example of **correct** code:

```python
def func():
    global x, y

    print(x, y)
```

## Further Reading

* [Ruff - consecutive-global-or-nonlocal-statements (FURB154)](https://docs.astral.sh/ruff/rules/consecutive-global-or-nonlocal-statements/)
* [Python documentation: the `global` statement](https://docs.python.org/3/reference/simple_stmts.html#the-global-statement)
* [Python documentation: the `nonlocal` statement](https://docs.python.org/3/reference/simple_stmts.html#the-nonlocal-statement)
