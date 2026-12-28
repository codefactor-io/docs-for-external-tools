Pattern: `#[deprecated]` without `note`

Issue: -

## Description

Without a `note`, users only see that the item is deprecated. They are not told why,
or what to use instead, and have to search for the answer themselves. Add a `note`
that gives the reason and names the replacement.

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
