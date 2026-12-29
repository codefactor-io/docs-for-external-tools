Pattern: Expectation on `current_url`

Issue: -

## Description

An expectation on `current_url` does not wait for the page to change, so the test can fail at random. Use the `have_current_path` matcher, which can match full URLs and waits. A regexp needs `url: true` to match the full URL and not only the path.

## Examples

```ruby
# bad
expect(page.current_url).to eq('https://example.com/login')
expect(current_url).to match(%r{/login})
expect(current_url).to match('login')
expect(page.current_url).to include('/login')

# good
expect(page).to have_current_path('https://example.com/login')
expect(page).to have_current_path(%r{/login}, url: true)
expect(page).to have_current_path(/login/, url: true)
```

## Further Reading

* [Capybara/RSpec/CurrentUrlExpectation](https://docs.rubocop.org/rubocop-capybara/latest/cops_capybara_rspec.html#capybararspeccurrenturlexpectation)
