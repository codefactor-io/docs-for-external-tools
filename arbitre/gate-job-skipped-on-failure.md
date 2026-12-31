Pattern: Gate job skipped on failure

Issue: -

## Description

A job checks the results of the jobs it needs, but its `if` has no status check function such as `always()` or `!cancelled()`. GitHub then skips the job when one of the needed jobs fails, so the check never sees the failure. A skipped job counts as passing for a required status check, so a pull request with failing tests can be merged.

Add `if: ${{ !cancelled() }}` or `if: always()` to the job. If the job already has a condition, add the function to it, for example `if: ${{ !cancelled() && github.ref == 'refs/heads/main' }}`.

## Examples

Example of **incorrect** code:

```yaml
on: push
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - run: npm test
  all-green:
    needs: [test]
    runs-on: ubuntu-latest
    steps:
      - run: test "${{ needs.test.result }}" = success
```

Example of **correct** code:

```yaml
on: push
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - run: npm test
  all-green:
    needs: [test]
    if: ${{ !cancelled() }}
    runs-on: ubuntu-latest
    steps:
      - run: test "${{ needs.test.result }}" = success
```

## Further Reading

* [arbitre - Gate jobs that are skipped when a job fails](https://arbitre.jdx.dev/checks#check-gate-job-skipped-on-failure)
* [arbitre - gate-job-skipped-on-failure](https://arbitre.jdx.dev/rules#gate-job-skipped-on-failure)
