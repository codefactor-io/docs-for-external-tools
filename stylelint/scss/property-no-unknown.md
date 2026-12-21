Pattern: Unknown property

Issue: -

## Description

Browsers ignore unknown CSS properties. Check for typos in property names, including nested SCSS properties that combine into a single name such as `font-weight`.

## Examples

Example of **incorrect** code:

```scss
.title {
  font: {
    wieght: bold;
  }
}
```

Example of **correct** code:

```scss
.title {
  font: {
    weight: bold;
  }
}
```

## Further Reading

* [stylelint-scss - property-no-unknown](https://github.com/stylelint-scss/stylelint-scss/blob/master/src/rules/property-no-unknown/README.md)
