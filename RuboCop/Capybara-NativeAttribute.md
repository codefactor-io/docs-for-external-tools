Pattern: Use of `native.attribute`

Issue: -

## Description

Read attributes with `Element#[]` instead of `native.attribute`, which depends on the driver.

## Examples

```ruby
# bad
find('.item').native.attribute(:id)
page.find('.item').native.attribute('aria-label')

# good
find('.item')[:id]
page.find('.item')['aria-label']
```

## Further Reading

* [Capybara/NativeAttribute](https://docs.rubocop.org/rubocop-capybara/latest/cops_capybara.html#capybaranativeattribute)
