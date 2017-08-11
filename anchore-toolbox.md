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
`--imageid <imageid>` | Process specified image ID
`--image <tag|imageid|digest>` | Process specified image tag/ID/digest
`--help` | Show this message and exit.

### Commands

Name | Description
---- | -----------
`delete` | Delete input image(s) from the Anchore DB
`export` | Export image anchore data to a JSON file.
`images
`import` | Import image anchore data from a JSON file.
`kubesync` | Communicate with kubernetes deployment via...
`setup-module-dev` | Setup a module development environment
`show` | Show image summary information
`show-analyzer-status` | Show analyzer status for specified image
`show-dockerfile` | Generate (or display actual) image Dockerfile
`show-familytree` | Show image family tree image IDs
`show-layers` | Show image layer IDs
`show-taghistory` | Show history of all known repo/tags for image
`unpack` | Unpack the specified image into a temp location
