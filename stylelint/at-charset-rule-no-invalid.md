Pattern: Invalid `@charset` rule

Issue: -

## Description

Browsers only recognize `@charset` at the very start of a CSS stylesheet. Write lowercase `@charset`, one space, a double-quoted encoding label, and a semicolon with no preceding space. Browsers ignore an invalid declaration and use another source to determine the encoding.

This rule is for standalone CSS files, not SCSS, Less, or CSS embedded in HTML.

## Examples

Example of **incorrect** code:

```css
@charset 'utf-8';
```

Example of **correct** code:

```css
@charset "utf-8";
```

## Further Reading

* [Stylelint - at-charset-rule-no-invalid](https://stylelint.io/user-guide/rules/at-charset-rule-no-invalid/)
