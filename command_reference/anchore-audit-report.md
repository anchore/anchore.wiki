Usage
-----

```
anchore audit report [OPTIONS]

    Show analysis report of the specified image(s).

    The analysis report includes information on:

        Image Id - The image id (as a hash)

    Type - The type of image (--imagetype option used when anchore analyze
    was run)

    CurrentTags - The current set of repo tags on the image

    AllTags - The set of all repo tags that have been on the image during
    analysis passes

    GateStatus - The overall aggregate gate output status: GO|STOP|WARN

    Size - The size in bytes of the image on disk          Counts - The
    counts for various attributes of the images such as packages, files,
    and suid files

    BaseDiffs - Differences of this image from its base image

    Report outputs these entries in a table format by default.
```

### Options

Name | Description
---- | -----------
`--extended-help` | Show extended help content, similar to manpage, and exit.
`--help` | Show this message and exit.
