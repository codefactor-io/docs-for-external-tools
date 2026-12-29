Pattern: Query option without effect

Issue: -

## Description

Capybara ignores some options in some queries, such as `count` in `find`. The query then checks less than it seems to.

This cop targets Capybara's built-in selectors. Set `DefaultSelector` to match `Capybara.default_selector`, or to `null` if it varies at runtime.

## Examples

```ruby
# bad
find('.row', count: 3)
find(:css, '.item', exact: true)
find('.item', text: /foo/, exact_text: true)
all(:css, '.item', match: :first)
expect(page).to have_css('.item', count: 3, minimum: 1)

# good
all('.row', count: 3)
find(:css, '.item')
find('.item', text: /foo/)
all(:css, '.item')
expect(page).to have_css('.item', count: 3)
```

### DefaultSelector: custom

```ruby
# bad
find(:css, '.item', text: /foo/, exact_text: true)

# good
find('.item', text: /foo/, exact_text: true)
```

## Further Reading

* [Capybara/IgnoredQueryOption](https://docs.rubocop.org/rubocop-capybara/latest/cops_capybara.html#capybaraignoredqueryoption)
