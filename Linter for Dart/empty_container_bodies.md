Pattern: Use of `{}` for empty container body

Issue: -

## Description

When a class, mixin, or extension has no members, end the declaration with `;` instead of `{}`.

Example of **incorrect** code:
```dart
class Event {}
```

Example of **correct** code:
```dart
class Event;
```

## Further Reading

* [Linter for Dart - empty_container_bodies](https://dart.dev/tools/linter-rules/empty_container_bodies)
