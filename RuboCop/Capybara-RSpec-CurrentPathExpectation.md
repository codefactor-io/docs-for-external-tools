Pattern: Expectation on `current_path`

Issue: -

## Description

An expectation on `current_path` does not wait for the page to change, so the test can fail at random. Use the `have_current_path` matcher on `page`, which waits until earlier actions, such as `click_link`, have completed.

## Examples

```ruby
# bad
expect(current_path).to eq('/callback')
expect(page.current_path).to eq('/callback')

# good
expect(page).to have_current_path('/callback', ignore_query: true)

# bad (does not support autocorrection when `match` with a variable)
expect(current_path).to match(variable)
```

## Further Reading

* [Capybara/RSpec/CurrentPathExpectation](https://docs.rubocop.org/rubocop-capybara/latest/cops_capybara_rspec.html#capybararspeccurrentpathexpectation)
