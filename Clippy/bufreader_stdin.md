Pattern: Unnecessary `BufReader` around `Stdin`

Issue: -

## Description

Standard input already has its own buffer. Wrapping it in a `BufReader` adds a second one,
so the same data is copied twice and the program does extra work for no benefit.
Read from `stdin.lock()` directly instead.

## What it does

Checks for usage of `BufReader::new` with `Stdin` or `StdinLock`.

## Examples

Example of **incorrect** code:

```rust
let reader = std::io::BufReader::new(std::io::stdin());
```

Example of **correct** code:

```rust
let stdin = std::io::stdin();
let reader = stdin.lock();
```

## Further Reading

* [Clippy - bufreader_stdin](https://clippy.rust-lang.org/stable/index.html#bufreader_stdin)
