Pattern: Unnecessary `Vec::as_slice()`

Issue: -

## Description

Slice methods such as `len()` can be called directly on a `Vec`, because Rust converts it to a slice
automatically. The extra `as_slice()` call changes nothing and only makes the code longer to read.
Remove it and call the method on the `Vec` itself.

## What it does

Looks for unnecessary calls to `as_slice()` on `Vec`.

## Examples

Example of **incorrect** code:

```rust
let v = vec![1, 2, 3];
let v_len = v.as_slice().len();
```

Example of **correct** code:

```rust
let v = vec![1, 2, 3];
let v_len = v.len();
```

## Further Reading

* [Clippy - unnecessary_as_slice](https://clippy.rust-lang.org/stable/index.html#unnecessary_as_slice)
