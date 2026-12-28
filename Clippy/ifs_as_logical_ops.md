Pattern: `if` replaceable with logical operator

Issue: -

## Description

`x && y` is more standard as a construction, and makes it clearer that this is just an and.
It is also less verbose.

## What it does

Warn about cases where `x && y` could be used in place of an if condition.

## Examples

Example of **incorrect** code:

```rust
fn b(b1: bool) -> bool {
    if b1 { a() } else { false }
}

```

Example of **correct** code:

```rust
fn b(b1: bool) -> bool {
    b1 && a()
}
```

## Further Reading

* [Clippy - ifs_as_logical_ops](https://clippy.rust-lang.org/stable/index.html#ifs_as_logical_ops)
