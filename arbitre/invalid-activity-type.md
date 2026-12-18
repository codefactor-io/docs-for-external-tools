Pattern: Invalid activity type

Issue: -

## Description

An event lists an activity type that GitHub Actions does not support for that event. For example, the `issues` event supports `opened`, not `created`.

Choose an activity type supported by the event.

## Examples

Example of **incorrect** code:

```yaml
on:
  issues:
    types: [created]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - run: echo hello
```

Example of **correct** code:

```yaml
on:
  issues:
    types: [opened]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - run: echo hello
```

## Further Reading

* [arbitre - Webhook events validation](https://arbitre.jdx.dev/checks#check-webhook-events)
* [arbitre - invalid-activity-type](https://arbitre.jdx.dev/rules#invalid-activity-type)
