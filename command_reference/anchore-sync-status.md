Usage
-----

```
anchore sync status [OPTIONS]

Show state of local anchore images and artifacts.

Returns structure output with the results of checks of local resources and
their staleness compared to the upstream service artifacts for items such
as vulnerability data and analysis db entries for subscription images.

The output of this command can be used to determine if/when to run a
catalog sync and check if new service data is available. This command will
use the network to check the service status.
```

### Options

Name | Description
---- | -----------
`--help` | Show this message and exit.
