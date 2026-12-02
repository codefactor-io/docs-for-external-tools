Pattern: Unsorted intersection type constituents

Issue: -

## Description

Use a consistent order for the types joined by `&` so intersections are easier to compare. The default order is alphabetical within each configured group.

Function intersections can act as overloads, so reordering them can change which signature TypeScript chooses. Perfectionist skips inline callable intersections by default, but it cannot detect every named callable type. Keep the original order where overload resolution depends on it.

## Examples

Example of **incorrect** code:

```typescript
type Account = Profile & Permissions & Identifiable;
```

Example of **correct** code:

```typescript
type Account = Identifiable & Permissions & Profile;
```

## Further Reading

* [Perfectionist - sort-intersection-types](https://perfectionist.dev/rules/sort-intersection-types)
