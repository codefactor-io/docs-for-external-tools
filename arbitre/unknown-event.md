Pattern: Unknown event

Issue: -

## Description

A workflow's `on` setting names an event that GitHub Actions does not recognize.

Correct the event name, such as using `pull_request` instead of `pullreq`.

## Examples

Example of **incorrect** code:

```yaml
on:
  pullreq:
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - run: echo hello
```

Example of **correct** code:

```yaml
on:
  pull_request:
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - run: echo hello
```

## Further Reading

* [arbitre - Webhook events validation](https://arbitre.jdx.dev/checks#check-webhook-events)
* [arbitre - unknown-event](https://arbitre.jdx.dev/rules#unknown-event)
