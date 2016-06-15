Usage
-----

```
anchore explore [OPTIONS] COMMAND [ARGS]...

    Explore image content via queries, visualizations and reports for the
    selected image(s).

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
`query` | Run specified query (leave blank to show list).
`report` | Show analysis report of the specified image(s).
`visualize` | Generate relationship graph of images.
