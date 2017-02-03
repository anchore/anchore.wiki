If you haven't installed the Anchore command-line tools yet, please [[start here|Installing-Anchore]]. 

## Initialization

The anchore tools must be run as the root user. For simplicity you may want to setup an alias that runs Anchore as root.

```
$ alias anchore='/usr/bin/sudo /usr/bin/anchore'
```

Once the tools are installed, you need to initialize your Anchore database with an initial sync:

```
$ anchore feeds sync
```

As the anchore tool fetches and processes metadata from the Anchore service, you will see output that looks like this:

```
$ anchore feeds sync
getting feed list from server ...
getting group list for feed: vulnerabilities
syncing data for subscribed feed (vulnerabilities) ...
	syncing group data: debian:9: ...
	syncing group data: ubuntu:16.04: ...
	syncing group data: centos:7: ...
...
```

## Next Steps

Anchore tools can be used to analyze your own application containers. Go to [[Analyzing Container Images|Analyzing-Container-Images]] for learning about Anchore analysis and how it can be used with other Anchore tools.
