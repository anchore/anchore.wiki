Usage
-----

```
anchore sync [OPTIONS] COMMAND [ARGS]...

Synchronization of images and metadata with the Anchore web service and
image sources.

The first command run on a new installation of anchore must be 'anchore
sync catalog' to initialize the local system. See the catalog subcommand
help for more information.
```

### Options

Name | Description
---- | -----------
`--extended-help` | Show extended help content, similar to manpage, and exit.
`--help` | Show this message and exit.

### Commands

Name | Description
---- | -----------
`catalog` | Update the local catalog with new data from the service
`status` | Show status of local system for synchronizations
`user-images` | Execute user-provided input/output scripts.
