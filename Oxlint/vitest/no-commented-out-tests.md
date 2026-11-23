Pattern: Commented out test

Issue: -

## Description

Commented-out tests do not run and can be forgotten. Restore the test so it runs again, use `test.skip()` to make a temporary skip visible, or delete the test if it is no longer needed.

## Examples

Example of **incorrect** code:
```javascript
// test("adds two numbers", () => {
//   expect(1 + 2).toBe(3);
// });
```

Example of **correct** code:
```javascript
test("adds two numbers", () => {
  expect(1 + 2).toBe(3);
});
```
