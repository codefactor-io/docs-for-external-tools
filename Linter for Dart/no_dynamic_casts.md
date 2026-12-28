Pattern: Implicit cast from `dynamic`

Issue: -

## Description

Assigning a `dynamic` value to a more specific type can fail at runtime. Use `as` to make the type check explicit.

Example of **incorrect** code:
```dart
void printCount(dynamic value) {
  int count = value;
  print(count);
}
```

Example of **correct** code:
```dart
void printCount(dynamic value) {
  int count = value as int;
  print(count);
}
```

## Further Reading

* [Linter for Dart - no_dynamic_casts](https://dart.dev/tools/linter-rules/no_dynamic_casts)
