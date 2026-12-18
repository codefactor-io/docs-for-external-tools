Pattern: Recursive YAML alias

Issue: -

## Description

A YAML alias refers to its own anchor, directly or through another alias. This creates a recursive value that GitHub Actions cannot use.

Remove the circular reference and use an alias only for a value that does not contain itself.

## Examples

Example of **incorrect** code:

```yaml
on: push
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - &recursive
        run: echo hello
        env: *recursive
```

Example of **correct** code:

```yaml
on: push
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - run: echo hello
        env: &variables
          MESSAGE: hello
      - run: echo "$MESSAGE"
        env: *variables
```

## Further Reading

* [arbitre - YAML anchors](https://arbitre.jdx.dev/checks#yaml-anchors)
* [arbitre - recursive-alias](https://arbitre.jdx.dev/rules#recursive-alias)
