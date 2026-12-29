Pattern: Expected hash without braces

Issue: -

## Description

Since Minitest 6.1, a hash without braces is passed to an expectation as keyword arguments, and the expected value becomes `nil`. `must_equal` then fails, and `wont_equal` passes without checking anything. Put braces around the hash.

The cop checks `must_equal`, `wont_equal`, `must_be_same_as` and `wont_be_same_as`.

## Examples

```ruby
# bad
_(actual).must_equal(a: 1)
_(actual).wont_equal(a: 1, **other)
_(actual).must_equal(**expected)

# good
_(actual).must_equal({a: 1})
_(actual).wont_equal({a: 1, **other})
_(actual).must_equal(expected)
```

## Further Reading

* [Minitest/ImplicitExpectationHash](https://docs.rubocop.org/rubocop-minitest/latest/cops_minitest.html#minitestimplicitexpectationhash)
