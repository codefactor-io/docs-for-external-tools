Pattern: Count query that is always true

Issue: -

## Description

A positive query with `minimum: 0` succeeds even when nothing matches, so the check can never fail. Remove the option, or add an upper limit.

## Examples

```ruby
# bad
expect(page).to have_css('.item', minimum: 0)
page.has_css?('.item', minimum: 0)

# good
expect(page).to have_css('.item')
expect(page).to have_css('.item', minimum: 0, maximum: 2)
all('.item', minimum: 0)
```

## Further Reading

* [Capybara/AlwaysTrueCountQuery](https://docs.rubocop.org/rubocop-capybara/latest/cops_capybara.html#capybaraalwaystruecountquery)
