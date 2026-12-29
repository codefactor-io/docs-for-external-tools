Pattern: Access to a window by position

Issue: -

## Description

The order of Capybara windows is undefined, so `windows.first` and `windows.last` can return any window. Use `window_opened_by` or `current_window` instead.

## Examples

```ruby
# bad
popup = windows.last
original = page.windows.first

# good
popup = window_opened_by { click_link 'Open' }
original = current_window
```

## Further Reading

* [Capybara/UnorderedWindowAccess](https://docs.rubocop.org/rubocop-capybara/latest/cops_capybara.html#capybaraunorderedwindowaccess)
