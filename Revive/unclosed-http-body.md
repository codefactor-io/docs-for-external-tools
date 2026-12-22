Pattern: Unclosed HTTP response body

Issue: -

## Description

Reading an HTTP response body does not close it. After checking the error, use `defer resp.Body.Close()` to release resources when the function returns.

## Examples

Example of **incorrect** code:

```go
func fetch(url string) ([]byte, error) {
	resp, err := http.Get(url)
	if err != nil {
		return nil, err
	}
	return io.ReadAll(resp.Body)
}
```

Example of **correct** code:

```go
func fetch(url string) ([]byte, error) {
	resp, err := http.Get(url)
	if err != nil {
		return nil, err
	}
	defer resp.Body.Close()
	return io.ReadAll(resp.Body)
}
```

## Further Reading

* [Revive - unclosed-http-body](https://revive.run/r/#unclosed-http-body)
