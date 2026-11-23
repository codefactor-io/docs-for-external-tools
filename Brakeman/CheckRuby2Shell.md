Pattern: Use of Ruby version vulnerable to Ruby2Shell

Issue: -

## Description

Brakeman reports this warning when the application uses a Ruby version affected by Ruby2Shell (CVE-2026-132825). The flaw is in Ruby's string case conversion and can lead to remote code execution.

Upgrade the Ruby runtime to at least `3.3.14` on the 3.3 series, `3.4.13` on the 3.4 series, or `4.0.10` on the 4.0 series. If you use Ruby 3.2 or an older affected series, move to a supported release that includes the fix.

## Further Reading

* [Ruby security advisory for CVE-2026-132825](https://github.com/ruby/ruby/security/advisories/GHSA-34m4-m9fh-gqp5)
