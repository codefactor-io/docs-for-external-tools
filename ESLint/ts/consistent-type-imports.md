Pattern: Missing `type` modifier on a type-only import

Issue: -

## Description

Use `import type` when an import is only used as a type. This makes it clear that the import will be removed from the generated JavaScript.

## Examples

Example of **incorrect** code:
```ts
import { User } from './user';

function displayName(user: User) {
  return user.name;
}
```

Example of **correct** code:
```ts
import type { User } from './user';

function displayName(user: User) {
  return user.name;
}
```

## Further Reading

* [typescript-eslint - consistent-type-imports](https://typescript-eslint.io/rules/consistent-type-imports/)
