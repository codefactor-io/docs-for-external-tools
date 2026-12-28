Pattern: Extra spacing outside `BinData` classes

Issue: -

## Description

Remove unnecessary spaces between Ruby expressions. Classes that inherit from `BinData` types are exempt so field declarations can stay aligned.

## Examples

```ruby
# bad
total =  price + tax

# good
total = price + tax
```

## Further Reading

* [Layout/ExtraSpacingWithBinDataIgnored](https://github.com/rapid7/metasploit-framework/blob/master/lib/rubocop/cop/layout/extra_spacing_with_bindata_ignored.rb)
