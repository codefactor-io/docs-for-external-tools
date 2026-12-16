Pattern: Long-form logical assignment

Issue: -

## Description

Use the ES2021 shorthand `||=`, `&&=`, or `??=` when a logical expression reads and updates the same target. The shorthand avoids repeating the target. By default, the rule prefers shorthand; the `never` option disallows it.

## Examples

Example of **incorrect** code:
```javascript
a = a || b;
a = a && b;
a = a ?? b;
a || (a = b);
a && (a = b);
a ?? (a = b);
```

Example of **correct** code:
```javascript
a ||= b;
a &&= b;
a ??= b;
```
