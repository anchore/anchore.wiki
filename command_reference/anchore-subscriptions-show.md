Usage
-----

```
anchore subscriptions show [OPTIONS] <repo>

Show the subscription options available and/or the current subscription
list.

Examples:

Show all tags for all available repos for subscription: 'anchore
subscriptions show --tags' Show all tags for centos available for
subscription: 'anchore subscriptions show centos --tags' Show only the
current subscriptions: 'anchore subscriptions show --subscribed'
```

### Options

Name | Description
---- | -----------
`--subscribed` | Show only the current subscription values
`--tags` | Show available tags, not just repo names
`--help` | Show this message and exit.
