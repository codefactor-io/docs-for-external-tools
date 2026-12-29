Pattern: Use of `Timecop`

Issue: -

## Description

Use Rails' own `ActiveSupport::Testing::TimeHelpers` instead of `Timecop`. The cop needs Rails 7.1 or newer.

The helpers must be included in the test setup:

```ruby
RSpec.configure do |config|
  config.include ActiveSupport::Testing::TimeHelpers
end
```

They round the time down to a whole second. Use `with_usec: true` when a test needs fractions of a second.

## Examples

```ruby
# bad
Timecop.freeze
Timecop.freeze(duration)
Timecop.freeze(time)

# good
freeze_time
travel(duration)
travel_to(time)

# bad
Timecop.return

# good
travel_back
```

## Further Reading

* [RSpecRails/Timecop](https://docs.rubocop.org/rubocop-rspec_rails/latest/cops_rspecrails.html#rspecrailstimecop)
