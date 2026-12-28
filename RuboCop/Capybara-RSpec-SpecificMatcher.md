Pattern: Generic Capybara matcher instead of a specific matcher

Issue: -

## Description

Use a matcher that names the element you expect, such as `have_button` instead of `have_css('button')`.

## Examples

```ruby
# bad
expect(page).to have_css('button')

# good
expect(page).to have_button
```

## Further Reading

* [Capybara/RSpec/SpecificMatcher](https://docs.rubocop.org/rubocop-capybara/latest/cops_capybara_rspec.html#capybararspecspecificmatcher)
