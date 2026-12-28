Pattern: Incorrect name for `useRef` result

Issue: -

## Description

Store the result of `useRef` in `ref` or a variable whose name ends in `Ref`, such as `inputRef`.

## Examples

Example of **incorrect** code:

```jsx
import { useRef } from "react";

function SearchBox() {
  const input = useRef(null);
  return <input ref={input} />;
}
```

Example of **correct** code:

```jsx
import { useRef } from "react";

function SearchBox() {
  const inputRef = useRef(null);
  return <input ref={inputRef} />;
}
```

## Further Reading

* [ESLint React - naming-convention-ref-name](https://eslint-react.xyz/docs/rules/naming-convention-ref-name)
