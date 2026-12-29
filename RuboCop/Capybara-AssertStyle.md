Pattern: Use of deprecated `assert_style`

Issue: -

## Description

`assert_style` is deprecated in Capybara. Use `assert_matches_style` instead.

## Examples

```ruby
# bad
page.find(:css, '#first').assert_style(display: 'block')

# good
page.find(:css, '#first').assert_matches_style(display: 'block')
```

## Further Reading

* [Capybara/AssertStyle](https://docs.rubocop.org/rubocop-capybara/latest/cops_capybara.html#capybaraassertstyle)
