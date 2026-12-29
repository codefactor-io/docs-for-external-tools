Pattern: Modal method without a block

Issue: -

## Description

Methods such as `accept_confirm` and `accept_prompt` need a block with the action that opens the modal.

## Examples

```ruby
# bad
accept_confirm
page.accept_prompt(with: 'answer')

# good
accept_confirm { click_button 'Delete' }
page.accept_prompt(with: 'answer', &trigger_modal)
```

## Further Reading

* [Capybara/ModalMethodWithoutBlock](https://docs.rubocop.org/rubocop-capybara/latest/cops_capybara.html#capybaramodalmethodwithoutblock)
