Pattern: Use of `Gem::Version` instead of `Rex::Version`

Issue: -

## Description

Use `Rex::Version` to parse and compare version numbers in Metasploit modules.

## Examples

```ruby
# bad
version = Gem::Version.new('1.2.3')

# good
version = Rex::Version.new('1.2.3')
```

## Further Reading

* [Lint/DeprecatedGemVersion](https://github.com/rapid7/metasploit-framework/blob/master/lib/rubocop/cop/lint/deprecated_gem_version.rb)
