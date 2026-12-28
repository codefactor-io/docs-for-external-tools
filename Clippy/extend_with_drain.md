Pattern: Missing use of `Vec::append()`

Issue: -

## Description

Using `append()` instead of `extend()` is more concise, and faster because the
`append()` method can take advantage of knowledge of the collection’s structure.

## What it does

Checks for use of `extend()` and `drain()` methods to transfer items from one `Vec`,
`VecDeque`, or `BinaryHeap` to another.

## Examples

Example of **incorrect** code:

```rust
let mut a = vec![1, 2, 3];
let mut b = vec![4, 5, 6];

a.extend(b.drain(..));
```

Example of **correct** code:

```rust
let mut a = vec![1, 2, 3];
let mut b = vec![4, 5, 6];

a.append(&mut b);
```

## Further Reading

* [Clippy - extend_with_drain](https://clippy.rust-lang.org/stable/index.html#extend_with_drain)
