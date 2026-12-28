Pattern: `#[must_use]` without reason

Issue: -

## Description

A reason explains why the return value must be used. Without it,
users only see a generic "unused must-use value" message which is less helpful.

## What it does

Checks for `#[must_use]` attributes without a reason.

## Examples

Example of **incorrect** code:

```rust
#[must_use]
fn compute() -> i32 { 42 }
```

Example of **correct** code:

```rust
#[must_use = "computation is expensive"]
fn compute() -> i32 { 42 }
```

## Further Reading

* [Clippy - must_use_without_reason](https://clippy.rust-lang.org/stable/index.html#must_use_without_reason)
