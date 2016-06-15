Usage
-----

```
anchore [OPTIONS] COMMAND [ARGS]...

Anchore is a tool to analyze, query, and curate container images. The
options at this top level control stdout and stderr verbosity and format.

The first command that must be run after installation is: 'anchore sync
catalog'. That will initialize the system and prepare the local install
for use.

High-level example flows:

Initialize the system and subscribe to 'ubuntu' image:

anchore sync catalog
anchore subscriptions add ubuntu
anchore sync catalog

Generate a summary report on all analyzed images

anchore explore report

Check gate output for nginx:latest:

anchore gate --image nginx:latest
```

### Options

Name | Description
---- | -----------
`--verbose` | Enable verbose output to stderr.
`--debug` | Developer debug output to stderr.
`--quiet` | Only errors to stderr, no status messages.
`--json` | Output formatted json to stdout.
`--plain` | Output formatted scriptable text to stdout.
`--version` | Show the version and exit.
`--extended-help` | Show extended help content, similar to manpage, and exit.
`--help` | Show this message and exit.

### Commands

Name | Description
---- | -----------
`analyze` | Perform analysis on specified image IDs.
`explore` | Search, report and query specified image IDs.
`gate` | Perform and view gate evaluation on selected images
`subscriptions` | Manage local subscriptions.
`sync` | Synchronize images and metadata
`system` | Anchore system-level operations, which do not...
`toolbox` | Useful tools and operations on images and containers
