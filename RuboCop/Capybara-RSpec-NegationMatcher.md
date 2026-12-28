Pattern: Inconsistent use of negative Capybara matchers

Issue: -

## Description

Use `have_no_*` for negative expectations by default. If `EnforcedStyle` is set to `not_to`, use `not_to have_*` instead.

## Examples

```ruby
# bad
expect(page).not_to have_button('Save')

# good
expect(page).to have_no_button('Save')
```

## Further Reading

* [Capybara/RSpec/NegationMatcher](https://docs.rubocop.org/rubocop-capybara/latest/cops_capybara_rspec.html#capybararspecnegationmatcher)
