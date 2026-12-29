Pattern: Chained `find` calls

Issue: -

## Description

Combine the selectors into one `find` call. It is faster than several chained calls, because it needs fewer DOM queries.

Set `DefaultSelector` to match `Capybara.default_selector`, or to `null` if it varies at runtime.

## Examples

```ruby
# bad
page.find('#foo').find('.bar')
page.find('#foo').find('.bar').find('.baz')

# good
page.find('#foo .bar')
page.find('#foo .bar .baz')
find('#form').find(:button, 'Save')
```

## Further Reading

* [Capybara/ChainedFind](https://docs.rubocop.org/rubocop-capybara/latest/cops_capybara.html#capybarachainedfind)
