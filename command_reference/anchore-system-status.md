Usage
-----

```
anchore system status [OPTIONS]

Print state of local anchore images and artifacts. Includes paths, cache
states, and configuration values.

Use the --config option to dump the current configuration that the system
is using. The configuration option returns structured output (yaml) or
json if using the --json option. All configuration values are populated,
with defaults if not explicitly overridden in the config file. The output
of this is suitable to create a new config file.
```

### Options

Name | Description
---- | -----------
`--config` | Output the currently used configuration yaml content
`--help` | Show this message and exit.
