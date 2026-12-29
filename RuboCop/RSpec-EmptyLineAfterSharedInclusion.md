Pattern: Missing empty line after shared example inclusion

Issue: -

## Description

Checks if there is an empty line after shared examples or a shared context are included. Several inclusions can stay together.

## Examples

```ruby
# bad
RSpec.describe User do
  include_context 'with_authentication'
  it { does_something }
end

# bad
RSpec.describe User do
  it_behaves_like 'a sortable'
  it { does_something }
end

# good
RSpec.describe User do
  include_context 'with_authentication'

  it { does_something }
end

# good
RSpec.describe User do
  it_behaves_like 'a sortable'

  it { does_something }
end

# good - multiple shared example inclusions grouped together
RSpec.describe User do
  include_context 'with_authentication'
  include_context 'with_authorization'

  it { does_something }
end
```

## Further Reading

* [RSpec/EmptyLineAfterSharedInclusion](https://docs.rubocop.org/rubocop-rspec/latest/cops_rspec.html#rspecemptylineaftersharedinclusion)
