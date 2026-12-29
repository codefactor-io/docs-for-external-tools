Pattern: Use of deprecated style matcher

Issue: -

## Description

`has_style?` and `have_style` are deprecated in Capybara. Use `matches_style?` and `match_style` instead.

## Examples

### When using `has_style?`

```ruby
# bad
expect(page.find(:css, 'first')
  .has_style?(display: 'block')).to be true

# good
expect(page.find(:css, 'first')
  .matches_style?(display: 'block')).to be true
```

### When using `have_style`

```ruby
# bad
expect(page).to have_style(display: 'block')

# good
expect(page).to match_style(display: 'block')
```

## Further Reading

* [Capybara/RSpec/MatchStyle](https://docs.rubocop.org/rubocop-capybara/latest/cops_capybara_rspec.html#capybararspecmatchstyle)
