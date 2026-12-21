Pattern: Redundant path segments in directive

Issue: -

## Description

Remove unnecessary `./` and `../` segments from directive paths to make it easier to see which file they reference.

Example of **incorrect** code:
```dart
import './utils.dart';
```

Example of **correct** code:
```dart
import 'utils.dart';
```

## Further Reading

* [Linter for Dart - simple_directive_paths](https://dart.dev/tools/linter-rules/simple_directive_paths)
