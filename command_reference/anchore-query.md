Usage
-----

```
anchore query [OPTIONS] <modulename>

    Image IDs can be specified as hash ids, repo names (e.g. centos), or
    tags (e.g. centos:latest).

    Execute the specified query (module) with any parameters it requires.
    Modules are scripts in a specific location.

    Each query has its own parameters and outputs.

    Examples using pre-defined queries:

    'anchore query --image nginx:latest list-packages all'     'anchore
    query has-package wget'     'anchore query --image nginx:latest list-
    files-detail all'     'anchore query cve-scan all'


```

### Options

Name | Description
---- | -----------
`--image <imageid>` | Process specified image ID
`--imagefile <file>` | Process image IDs listed in specified file
`--include-allanchore` | Include all images known by anchore
`--extended-help` | Show extended help content, similar to manpage, and exit.
`--help` | Show this message and exit.
