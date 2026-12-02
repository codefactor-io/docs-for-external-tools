Pattern: Unsorted enum members

Issue: -

## Description

Keep TypeScript enum members in the configured order so readers can find them quickly. The default order is alphabetical by member name.

When reordering an enum manually, preserve any numeric values that callers rely on. Members without an explicit initializer can take different values after a reorder.

## Examples

Example of **incorrect** code:

```typescript
enum Priority {
  Low = "low",
  High = "high",
  Medium = "medium",
}
```

Example of **correct** code:

```typescript
enum Priority {
  High = "high",
  Low = "low",
  Medium = "medium",
}
```

## Further Reading

* [Perfectionist - sort-enums](https://perfectionist.dev/rules/sort-enums)
