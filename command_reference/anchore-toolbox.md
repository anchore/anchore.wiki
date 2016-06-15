Usage
-----

```
anchore toolbox [OPTIONS] COMMAND [ARGS]...

A collection of tools for operating on images and containers and building
anchore modules.

Subcommands operate on the specified image passed in as --image <imgid>
```

### Options

Name | Description
---- | -----------
`--image <imageid>` | Process specified image ID  [required]
`--help` | Show this message and exit.

### Commands

Name | Description
---- | -----------
`setup-module-dev` | Setup a module development environment
`show-dockerfile` | Generate (or display actual) image Dockerfile
`show-familytree` | Show image family tree image IDs
`show-layers` | Show image layer IDs
`show-taghistory` | Show history of all known repo/tags for image
`unpack` | Unpack and Squash image to local filesystem
