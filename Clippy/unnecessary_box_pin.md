Pattern: Unnecessary `Box::pin()`

Issue: -

## Description

`Box::pin` creates an extra heap allocation for the pointee, while `pin!` creates a local `Pin<&mut T>`,
so this saves an extra heap allocation.

See the documentation for [`pin!`](https://doc.rust-lang.org/stable/std/pin/macro.pin.html)
for a more detailed explanation on how these two differ.

## What it does

Checks for calls to `Box::pin` with the `Pin<Box<_>>` not moved and only used in places where a `Pin<&mut _>`
suffices, in which case the `pin!` macro can be used.

## Examples

Example of **incorrect** code:

```rust

fn now_or_never<F: Future>(fut: F) -> Option<F::Output> {
    let mut fut = Box::pin(fut);

    match fut.as_mut().poll(&mut Context::from_waker(Waker::noop())) {
        Poll::Ready(val) => Some(val),
        Poll::Pending => None
    }
}
```

Example of **correct** code:

```rust

fn now_or_never<F: Future>(fut: F) -> Option<F::Output> {
    let mut fut = std::pin::pin!(fut);

    match fut.as_mut().poll(&mut Context::from_waker(Waker::noop())) {
        Poll::Ready(val) => Some(val),
        Poll::Pending => None
    }
}
```

## Known issues

Currently the lint is fairly limited and only emits a warning if the pinned box is used through `.as_mut()`
to prevent false positives w.r.t. lifetimes
(`Pin<Box<_>>` returned by `Box::pin` is `'static`, `Pin<&mut _>` returned by `pin!` is not).

The following works with `Box::pin` but not with `pin!`:
```rust
fn assert_static<T: 'static>(_: T) {}
assert_static(Box::pin(async {}));
```

Restricting to only lint `.as_mut()` means that we end up with a temporary in both cases,
so if it compiled with `.as_mut()`, then it ought to work with `pin!` as well.

## Further Reading

* [Clippy - unnecessary_box_pin](https://clippy.rust-lang.org/stable/index.html#unnecessary_box_pin)
