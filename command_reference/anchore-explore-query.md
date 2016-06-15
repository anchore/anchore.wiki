Usage
-----

```
anchore explore query [OPTIONS] <modulename>

    Execute the specified query (module) with any parameters it requires.
    Modules are scripts in a specific location.

    Each query has its own parameters and outputs.

    Examples using pre-defined queries:

    Query all images to see which have the package 'wget' installed:
    'anchore explore query has-package wget'


```

### Options

Name | Description
---- | -----------
`--extended-help` | Show extended help content, similar to manpage, and exit.
`--help` | Show this message and exit.
