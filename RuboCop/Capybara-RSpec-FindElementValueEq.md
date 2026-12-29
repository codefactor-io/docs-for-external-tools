Pattern: Expectation on the value of a found element

Issue: -

## Description

`find(...).value` reads the value once, without waiting for it to change. Use the `have_field` matcher, which waits for the expected value.

## Examples

```ruby
# bad
expect(find('input').value).to eq('foobar')
expect(find(:css, 'input').value).to eq('foobar')
expect(find_field('Email').value).to eq('user@example.com')

# good
expect(page).to have_field(with: 'foobar')
expect(page).to have_field('Email', with: 'user@example.com')
```

## Further Reading

* [Capybara/RSpec/FindElementValueEq](https://docs.rubocop.org/rubocop-capybara/latest/cops_capybara_rspec.html#capybararspecfindelementvalueeq)
