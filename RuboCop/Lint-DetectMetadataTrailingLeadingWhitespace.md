Pattern: Leading or trailing whitespace in module metadata

Issue: -

## Description

Remove spaces at the start or end of metadata keys and string values, including values in arrays.

## Examples

```ruby
# bad
def initialize
  super('Name ' => 'Example', 'Author' => [' Alex'])
end

# good
def initialize
  super('Name' => 'Example', 'Author' => ['Alex'])
end
```

## Further Reading

* [Lint/DetectMetadataTrailingLeadingWhitespace](https://github.com/rapid7/metasploit-framework/blob/master/lib/rubocop/cop/lint/detect_metadata_trailing_leading_whitespace.rb)
