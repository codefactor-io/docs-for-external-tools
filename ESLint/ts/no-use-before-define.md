Pattern: Reference before declaration

Issue: -

## Description

Declare variables before using them. Reading a `let` or `const` variable before it is initialized throws a `ReferenceError`.

## Examples

Example of **incorrect** code:
```ts
console.log(count);
const count = 3;
```

Example of **correct** code:
```ts
const count = 3;
console.log(count);
```

## Further Reading

* [typescript-eslint - no-use-before-define](https://typescript-eslint.io/rules/no-use-before-define/)
