Pattern: Too many items in single-line declaration block

Issue: -

## Description

Set an integer limit on the number of declarations between braces on one line. A selector can span several lines and its block still counts as single-line. Each custom property counts as a declaration. Nested blocks have their own counts.

## Examples

The examples use `1`.

**Incorrect**

```css
.notice,
.banner { color: navy; padding: 1rem; }
```

**Correct**

```css
.notice,
.banner {
  color: navy;
  padding: 1rem;
}
```

## Further Reading

* [stylelint - declaration-block-single-line-max-declarations](https://github.com/stylelint-stylistic/stylelint-stylistic/tree/main/lib/rules/declaration-block-single-line-max-declarations)
