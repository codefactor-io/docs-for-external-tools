Pattern: Regular expression without global flag in `matchAll()`

Issue: -

## Description

When `matchAll()` receives a regular expression without the global flag (`g`), it throws a `TypeError` instead of returning an iterator over the matches. Add `g` to the regular expression.

## Examples

Example of **incorrect** code:
```javascript
text.matchAll(/pattern/);
```

Example of **correct** code:
```javascript
text.matchAll(/pattern/g);
```
