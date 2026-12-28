Pattern: Missing primary constructor

Issue: -

## Description

Use a primary constructor to declare fields and initialize them directly in the class header.

Example of **incorrect** code:
```dart
class User {
  final String name;

  User(this.name);
}
```

Example of **correct** code:
```dart
class User(final String name);
```

## Further Reading

* [Dart - Primary constructors](https://dart.dev/language/primary-constructors)
