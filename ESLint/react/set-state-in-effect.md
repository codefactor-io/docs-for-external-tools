Pattern: Synchronous state update in an effect

Issue: -

## Description

Calling a state setter synchronously inside `useEffect` can trigger an extra render. If a value depends only on props or existing state, calculate it during rendering instead.

## Examples

Example of **incorrect** code:

```jsx
import { useEffect, useState } from "react";

function Greeting({ firstName, lastName }) {
  const [fullName, setFullName] = useState("");

  useEffect(() => {
    setFullName(`${firstName} ${lastName}`);
  }, [firstName, lastName]);

  return <p>Hello, {fullName}!</p>;
}
```

Example of **correct** code:

```jsx
function Greeting({ firstName, lastName }) {
  const fullName = `${firstName} ${lastName}`;
  return <p>Hello, {fullName}!</p>;
}
```

## Further Reading

* [ESLint React - set-state-in-effect](https://eslint-react.xyz/docs/rules/set-state-in-effect)
