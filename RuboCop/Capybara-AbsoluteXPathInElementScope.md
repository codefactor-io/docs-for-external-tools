Pattern: Absolute XPath search on an element

Issue: -

## Description

An XPath that starts with `//` searches from the document root, even when the query is called on an element. Use `.//` to search only inside the element.

## Examples

```ruby
# bad
page.find('.dialog').find(:xpath, '//button')
dialog = page.find('.dialog')
dialog.find(:xpath, '//button')
RSpec.describe 'dialog' do
  let(:dialog) { find('.dialog') }
  it { dialog.find(:xpath, '//button') }
end

# good
page.find('.dialog').find(:xpath, './/button')
page.find(:xpath, '//button')
```

## Further Reading

* [Capybara/AbsoluteXPathInElementScope](https://docs.rubocop.org/rubocop-capybara/latest/cops_capybara.html#capybaraabsolutexpathinelementscope)
