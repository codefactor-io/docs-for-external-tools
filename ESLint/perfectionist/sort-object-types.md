Pattern: Unsorted object type members

Issue: -

## Description

Order members of TypeScript object type literals consistently so their declarations are easy to scan. Use the project's configured sorting style and groups. This rule applies to type declarations such as `type User = { ... }`, not runtime object literals.

## Examples

Example of **incorrect** code:

```typescript
type User = {
  name: string;
  email: string;
  id: number;
};
```

Example of **correct** code:

```typescript
type User = {
  email: string;
  id: number;
  name: string;
};
```

## Further Reading

* [Perfectionist - sort-object-types](https://perfectionist.dev/rules/sort-object-types)
