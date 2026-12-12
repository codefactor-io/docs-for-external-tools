Pattern: Ignored error from deferred final write

Issue: -

## Description

Closing a `gzip`, `tar` or `zip` writer writes the last part of the archive, and `Commit` stores a database transaction. A plain `defer` drops the error these calls return, so your code can report success even though the file is broken or the data was never saved.

Call `Close` or `Commit` explicitly on the success path and return its error. A deferred `Close` can stay to clean up when an earlier step fails.

## Examples

Example of **incorrect** code:

```go
func archive(w io.Writer, files []string) error {
	tw := tar.NewWriter(w)
	defer tw.Close() // error is lost
	return addFiles(tw, files)
}
```

Example of **correct** code:

```go
func archive(w io.Writer, files []string) error {
	tw := tar.NewWriter(w)
	defer tw.Close() // only cleans up if addFiles fails
	if err := addFiles(tw, files); err != nil {
		return err
	}
	return tw.Close()
}
```

## Further Reading

* [Go - tar.Writer.Close](https://pkg.go.dev/archive/tar#Writer.Close)
* [Go - sql.Tx.Commit](https://pkg.go.dev/database/sql#Tx.Commit)
