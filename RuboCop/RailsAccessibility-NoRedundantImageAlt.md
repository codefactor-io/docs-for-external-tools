Pattern: Redundant word in image `alt` text

Issue: -

## Description

The `alt` text should not contain `image` or `picture`, as screen readers already announce the element as an image.

## Examples

```ruby
# bad
image_tag "cat.gif", alt: "Picture of a cat"

# good
image_tag "cat.gif", alt: "A black cat"
```

## Further Reading

* [RuboCop - RailsAccessibility/NoRedundantImageAlt](https://github.com/github/rubocop-rails-accessibility/blob/main/guides/no-redundant-image-alt.md)
* [W3C WAI Images Tutorial](https://www.w3.org/WAI/tutorials/images/)
