Pattern: Repeated append

Issue: -

## Description

Checks for consecutive calls to `append`.

Consecutive calls to `append` can be less efficient than batching them into
a single `extend`. Each `append` resizes the list individually, whereas an
`extend` can resize the list once for all elements.

### Known problems

This rule is prone to false negatives due to type inference limitations,
as it will only detect lists that are instantiated as literals or annotated
with a type annotation.

## Examples

Example of **incorrect** code:

```python
nums = [1, 2, 3]

nums.append(4)
nums.append(5)
nums.append(6)
```

Example of **correct** code:

```python
nums = [1, 2, 3]

nums.extend((4, 5, 6))
```

## Further Reading

* [Ruff - repeated-append (FURB113)](https://docs.astral.sh/ruff/rules/repeated-append/)
* [Python documentation: More on Lists](https://docs.python.org/3/tutorial/datastructures.html#more-on-lists)
