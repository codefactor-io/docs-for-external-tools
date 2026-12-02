Pattern: Unconditional state update during render

Issue: -

## Description

Calling a state setter unconditionally during render schedules another render. If each render makes the same update, React can get stuck in a loop and stop with a "Too many re-renders" error.

If the value comes from props or existing state, calculate it during render instead of storing a copy. For updates caused by a user action, call the setter in the event handler.

## Examples

Example of **incorrect** code:

```jsx
import { useState } from "react";

function Total({ price, quantity }) {
  const [total, setTotal] = useState(0);
  setTotal(price * quantity);

  return <span>{total}</span>;
}
```

Example of **correct** code:

```jsx
function Total({ price, quantity }) {
  const total = price * quantity;

  return <span>{total}</span>;
}
```

## Further Reading

* [React - set-state-in-render](https://react.dev/reference/eslint-plugin-react-hooks/lints/set-state-in-render)
