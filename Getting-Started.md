## Initialization

If you haven't installed the Anchore command-line tools yet, please [[start here|Installing-Anchore]]. 

The anchore tools must be run as the root user. For simplicity you may want to setup an alias that runs Anchore as root.

```
$ alias anchore='/usr/bin/sudo /usr/bin/anchore'
```

Once the tools are installed, you need to set up a couple of things. First, initialize your Anchore database with an initial sync:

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

## Exploring Images

Now that you've subscribed to an image or two, you can run some simple queries on the metadata that Anchore collects. Anchore has a wide range of queries available, including:

* package searches
* file analyses
* difference calculation between files and package lists
* CVE vulnerability information
* whether your container images can be updated from a new base container
* what packages are common across most of your containers
* ...and more!

### Package Queries

This command will show you which images have the package "dpkg" installed:

```
$ anchore query has-package dpkg
+--------------+----------------------+------------+---------+-----------------+
|   ImageID    |       Repo/Tag       | QueryParam | Package |     Version     |
+--------------+----------------------+------------+---------+-----------------+
| 2fa927b5cdd3 |    ubuntu:latest     |    dpkg    |   dpkg  | 1.18.4ubuntu1.1 |
+--------------+----------------------+------------+---------+-----------------+
```

You can also query the presence of a package in a particular image, by using the "--image" option. Note that this option is positional, and goes after the "query" command.

```
$ anchore query --image ubuntu has-package dpkg
+--------------+---------------+------------+---------+-----------------+
|   ImageID    |    Repo/Tag   | QueryParam | Package |     Version     |
+--------------+---------------+------------+---------+-----------------+
| 2fa927b5cdd3 | ubuntu:latest |    dpkg    |   dpkg  | 1.18.4ubuntu1.1 |
+--------------+---------------+------------+---------+-----------------+
```

If you try the same query for a package that doesn't exist, you'll see an empty table:

```
$ anchore query --image ubuntu has-package xyzzx
+---------+----------+------------+---------+---------+
| ImageID | Repo/Tag | QueryParam | Package | Version |
+---------+----------+------------+---------+---------+
+---------+----------+------------+---------+---------+
```

### List Files and Packages

Other queries that may be interesting are "list-files" and "list-packages". For example:

```
$ anchore query --image ubuntu list-files /etc
+--------------+---------------+--------------------------------------------+------------+
|   ImageID    |    Repo/Tag   |                    File                    | Permission |
+--------------+---------------+--------------------------------------------+------------+
| 2fa927b5cdd3 | ubuntu:latest |             /etc/adduser.conf             | -rw-r--r-- |
| 2fa927b5cdd3 | ubuntu:latest |        /etc/alternatives/awk.1.gz         | lrwxrwxrwx |
| 2fa927b5cdd3 | ubuntu:latest |           /etc/alternatives/awk           | lrwxrwxrwx |
| 2fa927b5cdd3 | ubuntu:latest |      /etc/alternatives/builtins.7.gz      | lrwxrwxrwx |
| 2fa927b5cdd3 | ubuntu:latest |            /etc/alternatives/             | drwxr-xr-x |
| 2fa927b5cdd3 | ubuntu:latest |        /etc/alternatives/nawk.1.gz        | lrwxrwxrwx |
...
```

These queries produce a lot of output, especially if you don't request a specific "--image". Each query command will provide syntax help if run without the required parameters.

### Other Queries

You can see a list of other queries by running:

```
$ anchore query
```

Running each query without parameters will show a brief help summary. These queries are provided by a plug-in module system, so expect more queries to be implemented every release. You can also write your own - see the [[Developing Anchore Modules| Anchore-Module-Dev]] guide for information about creating and/or contributing your own Anchore modules.

### JSON Output

*Every* anchore command can be instructed to output a JSON data structure for machine-parsable output:

```
$ anchore --json query --image ubuntu has-package dpkg
{"2fa927b5cdd31cdec0027ff4f45ef4343795c7a2d19a9af4f32425132a222330": {"querycommand": ["/root/.local//lib/anchore//queries/has-package.py", "/root/.local//var/anchore/querytmp/queryimages.9187694", "/root/.local//var/anchore/data/", "/root/.local//var/anchore/querytmp/query.1803000", "dpkg"], "queryparams": "dpkg", "result": {"header": ["ImageID", "Repo/Tag", "QueryParam", "Package", "Version"], "colcount": 5, "rows": [["2fa927b5cdd3", "ubuntu:latest", "dpkg", "dpkg", "1.18.4ubuntu1.1"]], "rowcount": 1}}}
```

### Other Output Options

In addition to JSON, there is a '--plain' option that can be specified for any anchore command that outputs the same table data but without extra characters, useful for scripting with grep/awk/sed/etc. tools:

```
$ anchore --plain query --image ubuntu has-package dpkg
ImageID Repo/Tag QueryParam Package Version

2fa927b5cdd3 ubuntu:latest dpkg dpkg 1.18.4ubuntu1.1

```

## Next Steps

Now that we've reviewed some of the basic functionality of the Anchore command-line tool, you can next learn about how to Anchore to analyze your own application containers ([[Analyzing Containers|Analyzing-Containers]]), apply policies to analyzed container images ([[CI/CD Gates|Gates]]), and perform additional queries on individual or collections of container images for review ([[Example Queries|Example-Queries]]).
