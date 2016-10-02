Usage
-----

```
anchore audit [OPTIONS] COMMAND [ARGS]...

    Image IDs can be specified as hash ids, repo names (e.g. centos), or
    tags (e.g. centos:latest).
```

### Options

Name | Description
---- | -----------
`--image <imageid>` | Process specified image ID
`--imagefile <file>` | Process image IDs listed in specified file
`--include-allanchore` | Include all images known by anchore
`--extended-help` | Show extended help content, similar to manpage, and exit.
`--help` | Show this message and exit.

### Commands

Name | Description
---- | -----------
`report` | Generate summarized report of specified images.
