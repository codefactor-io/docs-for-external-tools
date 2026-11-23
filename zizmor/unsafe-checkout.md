Pattern: Unsafe pull request checkout

Issue: -

## Description

From v7, `actions/checkout` refuses to check out code from a fork on privileged triggers such as `pull_request_target` and `workflow_run`. Setting `allow-unsafe-pr-checkout: true` turns this protection off, so untrusted pull request code runs with the repository's secrets and write permissions.

Remove `allow-unsafe-pr-checkout: true`. If the workflow must build pull request code, run it on the `pull_request` trigger instead.

## Examples

Example of **incorrect** code:

```yaml
on: pull_request_target

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
        with:
          ref: ${{ github.event.pull_request.head.sha }}
          allow-unsafe-pr-checkout: true
      - run: make test
```

Example of **correct** code:

```yaml
on: pull_request

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - run: make test
```

## Further Reading

* [zizmor - dangerous-checkout](https://docs.zizmor.sh/audits/#dangerous-checkout)
