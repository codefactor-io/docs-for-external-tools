Pattern: `NonNull::new_unchecked()` on `Box` pointer

Issue: -

## Description

`NonNull::new_unchecked` is an unsafe function with a safe alternative when coming
from a `Box`.

## What it does

Checks for uses of `NonNull::new_unchecked(Box::into_raw(x))`.

## Examples

Example of **incorrect** code:

```rust
use std::ptr::NonNull;
let one = Box::new(1);
let ptr = unsafe { NonNull::new_unchecked(Box::into_raw(one)) };
```

Example of **correct** code:

```rust
use std::ptr::NonNull;
let one = Box::new(1);
let ptr = Box::into_non_null(one);
```

## Further Reading

* [Clippy - nonnull_unchecked_on_box_ptr](https://clippy.rust-lang.org/stable/index.html#nonnull_unchecked_on_box_ptr)
