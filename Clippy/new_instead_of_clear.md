Pattern: Use of `new()` instead of `clear()`

Issue: -

## Description

The existing allocation is thrown away. `.clear()` empties the collection
without freeing the memory, so the next push/insert won't need to allocate.

## What it does

Checks for assignments of `Collection::new()` or `vec![]` to a collection
variable that was already initialized.

## Examples

Example of **incorrect** code:

```rust
let mut v = Vec::new();
v.push(1);
f(&v);
v = Vec::new();
```

Example of **correct** code:

```rust
let mut v = Vec::new();
v.push(1);
f(&v);
v.clear();
```

## Further Reading

* [Clippy - new_instead_of_clear](https://clippy.rust-lang.org/stable/index.html#new_instead_of_clear)
