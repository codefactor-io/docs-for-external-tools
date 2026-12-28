Pattern: `#[deprecated]` without `note`

Issue: -

## Description

This is typically used to provide an explanation about the deprecation
and preferred alternatives.

## What it does

Checks for attributes that deprecate items without a `note` field.

## Examples

Example of **incorrect** code:

```rust
#[deprecated]
pub fn foo() { /* ... */ }
```

Example of **correct** code:

```rust
#[deprecated(note = "foo was rarely used. Users should instead use bar")]
pub fn foo() { /* ... */ }
```

## Further Reading

* [Clippy - deprecated_attributes_without_note](https://clippy.rust-lang.org/stable/index.html#deprecated_attributes_without_note)
