Usage
-----

```
anchore sync user-images [OPTIONS] OPERATION

    Manages fetching and pushing user images. The operations are: 'input',
    'output', 'both'.

    By default, 'both' is invoked and will execute 'input' then 'output'
    operations in that order.

    Scripts are located as follows, assuming $INSTALL_LOC = distro-
    specific location where pip installs python packages

    input: $INSTALL_LOC/anchore/anchore-modules/inputs/     output:
    $INSTALL_LOC/anchore/anchore-modules/outputs/

    Scripts are executed in lexicographic order by filename and scripts
    must be marked as executable to be run.     See the README file in
    each directory for more information.


```

### Options

Name | Description
---- | -----------
`--extended-help` | Show extended help content, similar to manpage, and exit.
`--help` | Show this message and exit.
