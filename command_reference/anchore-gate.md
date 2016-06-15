Usage
-----

```
anchore gate [OPTIONS]

Runs gate checks on the specified image(s) or edits the image's gate
policy. The --editpolicy option is only valid for a single image.

The --image and --imagefile options are mutually exclusive.

Image IDs can be specified as hash ids, repo names (e.g. centos), or tags
(e.g. centos:latest).
```

### Options

Name | Description
---- | -----------
`--force` | Force gates to run even if they already have.
`--image <imageid>` | Process specified image ID. Cannot be combined with --imagefile
`--imagefile <file>` | Process image IDs listed in specified file. Cannot be combined with --image
`--include-allanchore` | Include all images known by anchore
`--editpolicy` | Edit the gate policies for specified image(s).
`--whitelist` | Edit evaluated gate triggers and optionally whitelist them.
`--extended-help` | Show extended help content, similar to manpage, and exit.
`--help` | Show this message and exit.
