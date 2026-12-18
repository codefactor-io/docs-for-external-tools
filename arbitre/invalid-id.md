Pattern: Invalid job or step ID

Issue: -

## Description

A job ID, step ID, or job ID referenced in `needs` does not follow the naming rules. IDs must start with a letter or `_` and contain only letters, digits, `-`, or `_`.

Rename the ID and update its references.

## Examples

Example of **incorrect** code:

```yaml
on: push

jobs:
  # ERROR: '.' cannot be contained in ID
  foo-v1.2.3:
    runs-on: ubuntu-latest
    steps:
      - run: echo 'job ID with version'
        # ERROR: ID cannot contain spaces
        id: echo for test
  # ERROR: ID cannot start with '-'
  -hello-world-:
    runs-on: ubuntu-latest
    steps:
      - run: echo 'oops'
  # ERROR: ID cannot start with numbers
  2d-game:
    runs-on: ubuntu-latest
    steps:
      - run: echo 'oops'
```

## Further Reading

* [arbitre - ID naming convention](https://arbitre.jdx.dev/checks#id-naming-convention)
* [arbitre - invalid-id](https://arbitre.jdx.dev/rules#invalid-id)
