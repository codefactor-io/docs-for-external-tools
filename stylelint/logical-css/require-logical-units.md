Pattern: Physical CSS unit instead of logical unit

Issue: -

## Description

Use logical units to size elements along the inline or block axis. For example, `vi` follows the root writing mode's inline axis, while `vw` always measures viewport width.

## Examples

Example of **incorrect** code:

```css
.panel {
  inline-size: 80vw;
}
```

Example of **correct** code:

```css
.panel {
  inline-size: 80vi;
}
```

## Further Reading

* [Logical CSS - require-logical-units](https://github.com/yuschick/stylelint-plugin-logical-css#require-logical-units)
