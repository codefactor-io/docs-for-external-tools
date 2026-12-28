Pattern: Incorrect name for `useId` result

Issue: -

## Description

Store the result of `useId` in `id` or a variable whose name ends in `Id`, such as `fieldId`.

## Examples

Example of **incorrect** code:

```jsx
import { useId } from "react";

function EmailField() {
  const field = useId();
  return <input id={field} type="email" />;
}
```

Example of **correct** code:

```jsx
import { useId } from "react";

function EmailField() {
  const fieldId = useId();
  return <input id={fieldId} type="email" />;
}
```

## Further Reading

* [ESLint React - naming-convention-id-name](https://eslint-react.xyz/docs/rules/naming-convention-id-name)
