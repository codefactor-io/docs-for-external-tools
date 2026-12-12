Pattern: Retried HTTP request without a fresh body

Issue: -

## Description

The body of an HTTP request is the data you send, such as JSON or a file, and Go can read it only once. The first send uses it up. If you send the same request again, its body is already empty, so the server gets a request without your data, or the retry fails with an error.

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
