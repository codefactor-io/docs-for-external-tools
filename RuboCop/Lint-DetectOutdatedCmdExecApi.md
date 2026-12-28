Pattern: Separate arguments passed to `cmd_exec`

Issue: -

## Description

Use `cmd_exec` for a single fixed command string. To pass arguments separately, use `create_process` with an `args` array.

## Examples

```ruby
# bad
cmd_exec('echo', 'hello')

# good
create_process('echo', args: ['hello'])
```

## Further Reading

* [Lint/DetectOutdatedCmdExecApi](https://github.com/rapid7/metasploit-framework/blob/master/lib/rubocop/cop/lint/detect_outdated_cmd_exec_api.rb)
