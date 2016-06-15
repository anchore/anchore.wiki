## Initialization

If you haven't installed the Anchore command-line tools yet, please [[start here|Installing-Anchore]]. 

The anchore tools must be run as the root user. For simplicity you may want to setup an alias that runs Anchore as root.

```
$ alias anchore='/usr/bin/sudo /usr/bin/anchore'
```

Once the tools are installed, you need to set up a couple of things. First, initialize your Anchore database with an initial sync:

```
$ anchore sync catalog
```

## Subscriptions

Anchore has a curated list of base container images to which you can subscribe. These images generally come from public container repositories such as DockerHub. Subscribing to images will pull them to your local Docker repository and allows you to run a variety of queries and reports on them.

Run the following command to display a list of available images and a list of the images to which you are subscribed:
```
$ anchore subscriptions show
```

To subscribe to an image, run:

```
$ anchore subscriptions add ubuntu
```

If you want to remove an image from your subscription list, run:

```
$ anchore subscriptions rm ubuntu
```

## Synchronization

Once you've subscribed to some images, run this command to synchronize the metadata for your subscribed images to your Anchore system, and to pull the images to your local Docker host from DockerHub:

```
$ anchore sync catalog
```

As the anchore tool fetches and processes metadata from the Anchore service, you will see output that looks like this:

```
$ anchore sync catalog
Syncing analysis metadata from Anchore service
[################################] 60/60 - 00:00:42
Syncing vulnerability data from Anchore service
[################################] 10/10 - 00:00:06
Pulling image: ubuntu:latest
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

This command will show you which images have the package "curl" installed:

```
$ anchore explore query has-package dpkg
+--------------+----------------------+------------+---------+-----------------+
|   ImageID    |       Repo/Tag       | QueryParam | Package |     Version     |
+--------------+----------------------+------------+---------+-----------------+
| 2fa927b5cdd3 |    ubuntu:latest     |    dpkg    |   dpkg  | 1.18.4ubuntu1.1 |
+--------------+----------------------+------------+---------+-----------------+
```

You can also query the presence of a package in a particular image, by using the "--image" option. Note that this option is positional, and goes after the "explore" command.

```
$ anchore explore --image ubuntu query has-package dpkg
+--------------+---------------+------------+---------+-----------------+
|   ImageID    |    Repo/Tag   | QueryParam | Package |     Version     |
+--------------+---------------+------------+---------+-----------------+
| 2fa927b5cdd3 | ubuntu:latest |    dpkg    |   dpkg  | 1.18.4ubuntu1.1 |
+--------------+---------------+------------+---------+-----------------+
```

If you try the same query for a package that doesn't exist, you'll see an empty table:

```
$ anchore explore --image ubuntu  query has-package xyzzx
+---------+----------+------------+---------+---------+
| ImageID | Repo/Tag | QueryParam | Package | Version |
+---------+----------+------------+---------+---------+
+---------+----------+------------+---------+---------+
```

### List Files and Packages

Other queries that may be interesting are "list-files" and "list-packages". For example:

```
$ anchore explore --image ubuntu query list-files /etc
+--------------+---------------+--------------------------------------------+------------+
|   ImageID    |    Repo/Tag   |                    File                    | Permission |
+--------------+---------------+--------------------------------------------+------------+
| 2fa927b5cdd3 | ubuntu:latest |             ./etc/adduser.conf             | -rw-r--r-- |
| 2fa927b5cdd3 | ubuntu:latest |        ./etc/alternatives/awk.1.gz         | lrwxrwxrwx |
| 2fa927b5cdd3 | ubuntu:latest |           ./etc/alternatives/awk           | lrwxrwxrwx |
| 2fa927b5cdd3 | ubuntu:latest |      ./etc/alternatives/builtins.7.gz      | lrwxrwxrwx |
| 2fa927b5cdd3 | ubuntu:latest |            ./etc/alternatives/             | drwxr-xr-x |
| 2fa927b5cdd3 | ubuntu:latest |        ./etc/alternatives/nawk.1.gz        | lrwxrwxrwx |
...
```

These queries produce a lot of output, especially if you don't request a specific "--image". Each query command will provide syntax help if run without the required parameters.

### Other Queries

You can see a list of other queries by running:

```
$ anchore explore query
```

Running each query without parameters will show a brief help summary. These queries are provided by a plug-in module system, so expect more queries to be implemented every release. You can also write your own - see the [[Developing Anchore Modules| Anchore-Module-Dev]] guide for information about creating and/or contributing your own Anchore modules.

### JSON Output

*Every* anchore command can be instructed to output a JSON data structure for machine-parsable output:

```
$ anchore --json explore --image ubuntu  query has-package dpkg
{"2fa927b5cdd31cdec0027ff4f45ef4343795c7a2d19a9af4f32425132a222330": {"querycommand": ["/root/.local//lib/anchore//queries/has-package.py", "/root/.local//var/anchore/querytmp/queryimages.9187694", "/root/.local//var/anchore/data/", "/root/.local//var/anchore/querytmp/query.1803000", "dpkg"], "queryparams": "dpkg", "result": {"header": ["ImageID", "Repo/Tag", "QueryParam", "Package", "Version"], "colcount": 5, "rows": [["2fa927b5cdd3", "ubuntu:latest", "dpkg", "dpkg", "1.18.4ubuntu1.1"]], "rowcount": 1}}}
```

### Other Output Options

In addition to JSON, there is a '--plain' option that can be specified for any anchore command that outputs the same table data but without extra characters, useful for scripting with grep/awk/sed/etc. tools:

```
$ anchore --plain explore --image ubuntu  query has-package dpkg
ImageID Repo/Tag QueryParam Package Version

2fa927b5cdd3 ubuntu:latest dpkg dpkg 1.18.4ubuntu1.1

```

## Next Steps

Now that we've reviewed some of the basic functionality of the Anchore command-line tool, you can next learn about how to Anchore to analyze your own application containers ([[Analyzing Containers|Analyzing-Containers]]), apply policies to analyzed container images ([[CI/CD Gates|Gates]]), and perform additional queries on individual or collections of container images for review ([[Example Queries|Example-Queries]]).
