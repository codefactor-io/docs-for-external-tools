Pattern: Use of `Function` type in JSDoc

Issue: -

## Description

The generic `Function` type does not describe what arguments a function accepts or what it returns. Use a function signature that specifies both.

## Examples

Example of **incorrect** code:

```javascript
/** @param {Function} onMessage */
function notify(onMessage) {
  onMessage("Ready");
}
```

Example of **correct** code:

```javascript
/** @param {function(string): void} onMessage */
function notify(onMessage) {
  onMessage("Ready");
}
```

## Further Reading

* [ESLint Plugin JSDoc - reject-function-type](https://github.com/gajus/eslint-plugin-jsdoc/blob/main/docs/rules/reject-function-type.md)
