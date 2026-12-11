Pattern: Goroutine leak on abandoned channel

Issue: -

## Description

A send on an unbuffered channel waits until someone receives it.
If your function stops receiving, the goroutine that sends waits forever, and its memory and any locks it holds are never freed.

This rule flags goroutines that can get stuck this way, when:

* you receive in a `select` that can take another case first, such as `<-ctx.Done()` or a timeout, or
* you start goroutines in a loop but receive only one value.

The easiest fix is to give the channel a buffer big enough for every send.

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
