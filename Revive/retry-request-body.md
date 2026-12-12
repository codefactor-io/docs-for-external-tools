Pattern: Retried HTTP request without a fresh body

Issue: -

## Description

Sending an `*http.Request` reads its body to the end. If you retry with the same request, there is no body left to send, so the retry fails or the server gets no data.

Before each retry, take a fresh body from `req.GetBody` or build a new request. `http.NewRequest` sets `GetBody` only for `*bytes.Buffer`, `*bytes.Reader` and `*strings.Reader` bodies. `req.Clone` does not help, because the copy shares the same body.

## Examples

Example of **incorrect** code:

```go
func upload(url string, payload []byte) (*http.Response, error) {
	req, err := http.NewRequest(http.MethodPost, url, bytes.NewReader(payload))
	if err != nil {
		return nil, err
	}
	resp, err := http.DefaultClient.Do(req)
	for i := 0; i < 3 && err != nil; i++ {
		resp, err = http.DefaultClient.Do(req) // body was already read
	}
	return resp, err
}
```

Example of **correct** code:

```go
func upload(url string, payload []byte) (*http.Response, error) {
	req, err := http.NewRequest(http.MethodPost, url, bytes.NewReader(payload))
	if err != nil {
		return nil, err
	}
	resp, err := http.DefaultClient.Do(req)
	for i := 0; i < 3 && err != nil; i++ {
		if req.Body, err = req.GetBody(); err != nil {
			return nil, err
		}
		resp, err = http.DefaultClient.Do(req)
	}
	return resp, err
}
```

## Further Reading

* [Go - http.Request](https://pkg.go.dev/net/http#Request)
* [Go - http.NewRequestWithContext](https://pkg.go.dev/net/http#NewRequestWithContext)
