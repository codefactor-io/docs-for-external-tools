Pattern: Unsupported action runtime

Issue: -

## Description

An action version uses a runtime that GitHub Actions no longer supports, such as Node.js 16.

Update the action to a version that uses a supported runtime.

## Examples

Example of **incorrect** code:

```yaml
on: push
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
```

Example of **correct** code:

```yaml
on: push
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
```

## Further Reading

* [arbitre - Popular actions with a runner that is too old](https://arbitre.jdx.dev/checks#detect-outdated-popular-actions)
* [arbitre - outdated-action-runner](https://arbitre.jdx.dev/rules#outdated-action-runner)
