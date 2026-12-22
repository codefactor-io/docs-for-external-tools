Pattern: Temporary variable used only for its address

Issue: -

## Description

In Go 1.26 and later, use `new(value)` to get a pointer to a copy of the value without declaring a temporary variable.

## Examples

Example of **incorrect** code:

```go
func defaultLimit() *int {
	limit := 100
	return &limit
}
```

Example of **correct** code:

```go
func defaultLimit() *int {
	return new(100)
}
```

## Further Reading

* [Revive - use-new](https://revive.run/r/#use-new)
