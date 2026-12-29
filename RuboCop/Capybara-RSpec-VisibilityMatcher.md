Pattern: Use of boolean visibility in a matcher

Issue: -

## Description

`visible: false` finds both visible and hidden elements, not only hidden ones. Use `:all`, `:hidden` or `:visible` to make the check clear.

Set `DefaultSelector` to match `Capybara.default_selector`, or to `null` if it varies at runtime.

## Examples

```ruby
# bad
expect(page).to have_selector('.foo', visible: true)
expect(page).to have_css('.foo', visible: false)
expect(page).to have_link('my link', visible: false)

# good
expect(page).to have_selector('.foo', visible: :visible)
expect(page).to have_css('.foo', visible: :all)
expect(page).to have_link('my link', visible: :hidden)
```

## Further Reading

* [Capybara/RSpec/VisibilityMatcher](https://docs.rubocop.org/rubocop-capybara/latest/cops_capybara_rspec.html#capybararspecvisibilitymatcher)
