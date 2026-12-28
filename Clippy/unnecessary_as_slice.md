Pattern: Unnecessary `Vec::as_slice()`

Issue: -

## Description

Calling `as_slice()` on a `Vec` before calling a method on it may be unnecessary because `Vec`s auto-dereference as slices.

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
