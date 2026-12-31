Pattern: Hardcoded path to a file fixture

Issue: -

## Description

Use `file_fixture` to look up files relative to the configured fixture directory, which defaults to `spec/fixtures/files`.

## Examples

```ruby
# bad
Rails.root.join('spec', 'fixtures', 'files', 'invoice.pdf')

# good
file_fixture('invoice.pdf')
```

## Further Reading

* [RSpecRails/FileFixture](https://docs.rubocop.org/rubocop-rspec_rails/latest/cops_rspecrails.html#rspecrailsfilefixture)
