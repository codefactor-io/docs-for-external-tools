Pattern: Redundant `var` declaration

Issue: -

## Description

A short declaration (`:=`) can declare `err` along with `data`. Remove the earlier `var` if the variable is unused before `:=` and its inferred type stays the same.

## Examples

Example of **incorrect** code:

```go
func read(path string) ([]byte, error) {
	var err error
	data, err := os.ReadFile(path)
	return data, err
}
```

Example of **correct** code:

```go
func read(path string) ([]byte, error) {
	data, err := os.ReadFile(path)
	return data, err
}
```

## Further Reading

* [Revive - redundant-var-decl](https://revive.run/r/#redundant-var-decl)
