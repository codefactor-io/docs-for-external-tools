Pattern: Missing line breaks in module metadata

Issue: -

## Description

Inside `super`, start `update_info` or `merge_info` and each of its arguments on separate lines. Put the two closing parentheses on separate lines as well.

## Examples

```ruby
# bad
def initialize(info = {})
  super(update_info(info, 'Name' => 'Example'))
end

# good
def initialize(info = {})
  super(
    update_info(
      info,
      'Name' => 'Example'
    )
  )
end
```

## Further Reading

* [Layout/ModuleHashOnNewLine](https://github.com/rapid7/metasploit-framework/blob/master/lib/rubocop/cop/layout/module_hash_on_new_line.rb)
