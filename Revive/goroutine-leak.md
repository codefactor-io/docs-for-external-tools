Pattern: Goroutine blocked on an unbuffered channel

Issue: -

## Description

A goroutine can block forever on an unbuffered send if the receiver exits early or reads fewer results than the senders produce.

A one-slot buffer is enough for the single send shown below. For an unknown number of sends, keep receiving or let senders stop on cancellation.

## Examples

Example of **incorrect** code:

```go
func fetch(ctx context.Context) ([]byte, error) {
	results := make(chan []byte)
	go func() {
		results <- download() // stuck if ctx is done first
	}()
	select {
	case <-ctx.Done():
		return nil, ctx.Err()
	case b := <-results:
		return b, nil
	}
}
```

Example of **correct** code:

```go
func fetch(ctx context.Context) ([]byte, error) {
	results := make(chan []byte, 1)
	go func() {
		results <- download()
	}()
	select {
	case <-ctx.Done():
		return nil, ctx.Err()
	case b := <-results:
		return b, nil
	}
}
```

## Further Reading

* [Go - Pipelines and cancellation](https://go.dev/blog/pipelines#stopping-short)
