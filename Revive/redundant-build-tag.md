Pattern: Redundant Go build tag

Issue: -

## Description

Remove build tags that repeat a constraint already imposed by the file name, the project's Go version, or another build directive. For example, Go already limits `sqlite3_windows.go` to Windows builds.

## Examples

Example of **incorrect** code:

```go
//go:build windows

package sqlite3
```

Example of **correct** code:

```go
package sqlite3
```

## Further Reading

* [Revive - redundant-build-tag](https://revive.run/r/#redundant-build-tag)
