Usage
-----

```
anchore analyze [OPTIONS]

Invokes the anchore analyzer on the specified image(s).

To include multiple images use the --imagefile, no option, or --include-
allanchore options. To exclude specific images from analysis, use the
--excludefile option.

One of --imagetype or --dockerfile are required for an analysis run. Use
--dockerfile whenever possible as the inclusion of the dockerfile for an
image associates the dockerfile and image for later use in queries etc.
The --dockerfile option is only valid in combination with the --image
option.

When using --imagetype, use 'none' to specify that the image(s) is an
unknown or user image and use 'base' to specify that the image(s) are
approved base images to be used to build other images--'golden' images.

Image IDs can be specified as hash ids, repo names (e.g. centos), or tags
(e.g. centos:latest).
```

### Options

Name | Description
---- | -----------
`--force` | Force analysis even if existing analysis is found in db.
`--image <imageid>` | Process specified image ID
`--imagefile <file>` | Process image IDs listed in specified file.
`--include-allanchore` | Include all images known by anchore, as found in host-local db
`--dockerfile <file>` | Dockerfile of the image to analyze.
`--imagetype <typetext>` | Specify the type of image that is being analyzed (use "none" if unknown).
`--skipgates` | Do not run gates as part of analysis.
`--excludefile <file>` | Name of file containing images to exclude during analysis. Each line is an image name/id
`--extended-help` | Show extended help content, similar to manpage, and exit.
`--help` | Show this message and exit.
