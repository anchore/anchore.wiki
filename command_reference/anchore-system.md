Usage
-----

```
anchore system [OPTIONS] COMMAND [ARGS]...

Anchore system-level operations, which do not operate on resources, but
the overall system itself.

System includes subcommands to backup, restore, and view status info on
the local system.
```

### Options

Name | Description
---- | -----------
`--help` | Show this message and exit.

### Commands

Name | Description
---- | -----------
`backup` | Backup the Anchore data locally to a tarball.
`restore` | Restore Anchore data from a tarball
`status` | Print state of local anchore images and...
