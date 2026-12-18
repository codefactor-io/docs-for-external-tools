Pattern: Unknown or retired runner label

Issue: -

## Description

A `runs-on` label is unknown or belongs to a runner image that GitHub has retired. A job cannot start without a matching runner.

Choose a supported label, or register custom self-hosted runner labels in arbitre's configuration.

## Examples

Example of **incorrect** code:

```yaml
on: push
jobs:
  test:
    runs-on: linux-latest
    steps:
      - run: echo hello
```

Example of **correct** code:

```yaml
on: push
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - run: echo hello
```

## Further Reading

* [arbitre - Runner labels](https://arbitre.jdx.dev/checks#check-runner-labels)
* [arbitre - unknown-runner-label](https://arbitre.jdx.dev/rules#unknown-runner-label)
