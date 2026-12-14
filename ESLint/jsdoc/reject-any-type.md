Pattern: Use of `any` or `*` in JSDoc

Issue: -

## Description

JSDoc types such as `any` and `*` give callers no useful type information. Use the most specific type that describes the value.

## Examples

Example of **incorrect** code:

```javascript
/** @param {any} name */
function formatName(name) {
  return name.trim();
}
```

Example of **correct** code:

```javascript
/** @param {string} name */
function formatName(name) {
  return name.trim();
}
```

## Further Reading

* [ESLint Plugin JSDoc - reject-any-type](https://github.com/gajus/eslint-plugin-jsdoc/blob/main/docs/rules/reject-any-type.md)
