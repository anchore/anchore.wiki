Usage
-----

```
anchore subscriptions [OPTIONS] COMMAND [ARGS]...

Manage local subscriptions. Subscriptions are selections from the anchore
service for images to pull. These commands affect the set of images that
will get pulled down during a catalog sync. see anchore-sync-catalog(1).

The list of available tags must be populated from the anchore service, so
you first must run 'anchore sync catalog' to get populate the list of
options.

Examples:  anchore subscriptions show --tags ubuntu anchore subscriptions
add ubuntu:wiley
```

### Options

Name | Description
---- | -----------
`--help` | Show this message and exit.

### Commands

Name | Description
---- | -----------
`add` | Add image tags to the subscription list
`rm` | Remove entries from the subscription list
`show` | Show available subscription options.
