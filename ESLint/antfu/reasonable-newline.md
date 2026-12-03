Pattern: Missing line breaks in complex expression

Issue: -

## Description

Put complex object and array literals on multiple lines. The rule considers both length and the number of entries, and can require breaks for nested structures, function calls, or multiple spreads even in short literals.

For complex ternaries, start `?` and `:` on new lines. Simple expressions can stay on one line. The rule inserts line breaks but leaves indentation and trailing commas to other rules.

Example of **incorrect** code:

```javascript
const settings = { ...defaults, ...overrides }
const label = isReady(task) ? 'Ready' : 'Waiting'
```

Example of **correct** code:

```javascript
const settings = {
  ...defaults,
  ...overrides,
}
const label = isReady(task)
  ? 'Ready'
  : 'Waiting'
```

## Further Reading

* [Antfu - reasonable-newline](https://github.com/antfu/eslint-plugin-antfu/blob/main/src/rules/reasonable-newline.md)
