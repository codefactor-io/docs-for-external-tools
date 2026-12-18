Pattern: Positive `tabindex`

Issue: -

## Description

A positive `tabindex` changes the natural tab order, which is error-prone and confusing for keyboard and screen reader users. Use `0` or `-1` and order elements in the markup instead.

## Examples

```ruby
# bad
button_tag "Continue", tabindex: 3

# good
button_tag "Continue", tabindex: -1
```

## Further Reading

* [RuboCop - RailsAccessibility/NoPositiveTabindex](https://github.com/github/rubocop-rails-accessibility/blob/main/guides/no-positive-tabindex.md)
* [WCAG F44: tab order that does not preserve meaning](https://www.w3.org/TR/WCAG20-TECHS/F44.html)
