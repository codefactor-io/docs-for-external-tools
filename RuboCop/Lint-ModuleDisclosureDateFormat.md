Pattern: Incorrect `DisclosureDate` format

Issue: -

## Description

Use `YYYY-MM-DD` for a module's `DisclosureDate`, with two digits each for the month and day.

## Examples

```ruby
# bad
def initialize
  super('DisclosureDate' => 'Jan 3 2020')
end

# good
def initialize
  super('DisclosureDate' => '2020-01-03')
end
```

## Further Reading

* [Lint/ModuleDisclosureDateFormat](https://github.com/rapid7/metasploit-framework/blob/master/lib/rubocop/cop/lint/module_disclosure_date_format.rb)
