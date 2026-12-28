Pattern: Negative expectation immediately after `visit`

Issue: -

## Description

A negative expectation can pass before the page finishes loading. Check for something that should appear on the new page before checking what should be absent.

## Examples

```ruby
# bad
visit account_path
expect(page).to have_no_link('Sign in')
expect(page).to have_text('Account')

# good
visit account_path
expect(page).to have_text('Account')
expect(page).to have_no_link('Sign in')
```

## Further Reading

* [Capybara/RSpec/NegationMatcherAfterVisit](https://docs.rubocop.org/rubocop-capybara/latest/cops_capybara_rspec.html#capybararspecnegationmatcheraftervisit)
