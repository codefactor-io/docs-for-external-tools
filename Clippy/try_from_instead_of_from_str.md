Pattern: Use of `TryFrom<&str>` instead of `FromStr`

Issue: -

## Description

`FromStr` is the idiomatic trait for parsing a string and should be preferred over `TryFrom`
when doing so. Implementing `FromStr` allows the the use of `str::parse` to make the intent
of the conversion clearer at the conversion site.

## What it does

Checks for implementations of `TryFrom<&str>` which could be implementations of `FromStr`.

## Examples

Example of **incorrect** code:

```rust
impl TryFrom<&str> for MyType {
    type Error = MyError;
    fn try_from(value: &str) -> Result<Self, Self::Error> {
    }
}
```

Example of **correct** code:

```rust
impl FromStr for MyType {
    type Err = MyError;
    fn from_str(value: &str) -> Result<Self, Self::Err> {
    }
}
```

## Known problems

It's not always possible to convert a `TryFrom<&str>` implementation into a `FromStr` one.
For example:

```rust
// Cannot be converted into a `FromStr` impl because the `Error`
// associated type has a lifetime, which cannot be constrained in
// `FromStr`.
impl<'a> TryFrom<&'a str> for T {
    type Error = &'a str;

    fn try_from(_value: &str) -> Result<Self, Self::Error> {
        Ok(T)
    }
}
```

## Further Reading

* [Clippy - try_from_instead_of_from_str](https://clippy.rust-lang.org/stable/index.html#try_from_instead_of_from_str)
