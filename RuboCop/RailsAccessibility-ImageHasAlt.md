Pattern: Image without `alt` text

Issue: -

## Description

Images should have an `alt` attribute with meaningful text, or an empty string for decorative images, so screen readers can describe them.

## Examples

```ruby
# bad
image_tag "spinner.gif", size: "12x12"

# good
image_tag "spinner.gif", size: "12x12", alt: "Loading"

# good, decorative image
image_tag "spinner.gif", size: "12x12", alt: ""
```

## Further Reading

* [RuboCop - RailsAccessibility/ImageHasAlt](https://github.com/github/rubocop-rails-accessibility/blob/main/guides/image-has-alt.md)
* [W3C WAI Images Tutorial](https://www.w3.org/WAI/tutorials/images/)
