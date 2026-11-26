Pattern: Library API incompatible with memoization

Issue: -

## Description

Some library APIs rely on components re-rendering when their data changes. Manual or automatic memoization can reuse a stale result, leaving the UI out of date. Use a memoization-compatible API or pass the data the component needs as props.

## Examples

Example of **incorrect** code:
```jsx
import { useReactTable } from "@tanstack/react-table";

function RowCount({ columns, data }) {
  const table = useReactTable({ columns, data });
  return <div>{table.getRowModel().rows.length}</div>;
}
```

Example of **correct** code:
```jsx
function RowCount({ rows }) {
  return <div>{rows.length}</div>;
}
```
