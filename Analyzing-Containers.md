# Analyzing Container Images

When you first initialize anchore (using the 'sync catalog' operation), the system is seeded with pre-analyzed container image data for the images to which you have subscribed.  In this document, we demonstrate how to next use the Anchore command-line tool to analyze your own container images, adding their data to the sum of container image data that the anchore tool has access to in order to perform future policy gating and query actions.  Analyzing images is very simple, and can be done either on an individual container image/Dockerfile or a batch of container images/Dockerfiles listed in a file.

## Create Container Images

To get started, lets take an example Dockerfile and quickly build a docker image.  This example assumes that you have subscribed to the 'ubuntu' container with 'anchore subscriptions add ubuntu; anchore sync catalog' from the previous section.

```
$ cd ~/devgood/
$ cat Dockerfile
FROM ubuntu:latest
RUN apt-get update && apt-get -y install wget
CMD ["/bin/echo", "HELLO WORLD"]
# docker build -t devgood --no-cache=True .
...
...
$ docker images devgood
REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
devgood             latest              89fbcb00e7a2        16 seconds ago      166.8 MB
```

## Analyzing Images

Now that we have built a simple container image in docker that is available for analysis, we call the anchore tool to analyze the image (and its intermediate layers) and store its data in its local database:

```
$ anchore analyze --image devgood --dockerfile ~/devgood/Dockerfile 
Analyzing image: devgood
89fbcb00e7a2: analyzing ...
89fbcb00e7a2: analyzed.
2fa927b5cdd3: analyzed.
12532c73da04: analyzing ...
12532c73da04: analyzed.
89fbcb00e7a2 to 2fa927b5cdd3: comparing ...
89fbcb00e7a2 to 2fa927b5cdd3: compared.
89fbcb00e7a2: evaluating policies ...
89fbcb00e7a2: evaluated.
2fa927b5cdd3: evaluating policies ...
2fa927b5cdd3: evaluated.
12532c73da04: evaluating policies ...
12532c73da04: evaluated.
```

Now, we can inspect the new image with all of the anchore queries, like we did with the anchore base images from the previous section:

```
$ anchore query --image devgood has-package dpkg wget
+--------------+----------------+------------+---------+----------------+
|   ImageID    |    Repo/Tag    | QueryParam | Package |    Version     |
+--------------+----------------+------------+---------+----------------+
| 89fbcb00e7a2 | devgood:latest |    dpkg    |   dpkg  | 1.18.4ubuntu1. |
|              |                |            |         |       1        |
| 89fbcb00e7a2 | devgood:latest |    wget    |   wget  | 1.17.1-1ubuntu |
|              |                |            |         |       1        |
+--------------+----------------+------------+---------+----------------+
```

Another interesting query is shown below, where we can see how the new application container image (devgood) compares to its base image (ubuntu:latest) from which it was derived (see the FROM line in the Dockerfile we used to build the devgood image):

```
$ anchore query --image devgood show-pkg-diffs base
+--------------+--------------+----------------+--------------+-------------------+---------------------+
|   ImageId    |   Repo/Tag   | CompareImageId |   Package    | InputImageVersion | CompareImageVersion |
+--------------+--------------+----------------+--------------+-------------------+---------------------+
| 89fbcb00e7a2 | devgood:late |      base      |     wget     |    1.17.1-1ubun   |     NOTINSTALLED    |
|              |      st      |                |              |        tu1        |                     |
| 89fbcb00e7a2 | devgood:late |      base      |     ca-      |    20160104ubun   |     NOTINSTALLED    |
|              |      st      |                | certificates |        tu1        |                     |
| 89fbcb00e7a2 | devgood:late |      base      | libssl1.0.0: |      1.0.2g-      |     NOTINSTALLED    |
|              |      st      |                |    amd64     |     1ubuntu4.1    |                     |
| 89fbcb00e7a2 | devgood:late |      base      | libidn11:amd |    1.32-3ubuntu   |     NOTINSTALLED    |
|              |      st      |                |      64      |         1         |                     |
| 89fbcb00e7a2 | devgood:late |      base      |   openssl    |      1.0.2g-      |     NOTINSTALLED    |
|              |      st      |                |              |     1ubuntu4.1    |                     |
+--------------+--------------+----------------+--------------+-------------------+---------------------+
```

### Batch Image Analysis

If you have a list of application containers that are built on your docker host that you would like to analyze, you can perform a batch analysis on all of the images with one anchore command, using the '--imagelist <file>' option instead of the '--image <imagename>' option to anchore:

```
$ cat myimages.txt
devgood /home/foobar/devgood/Dockerfile
devbad /home/foobar/devbad/Dockerfile
$ anchore analyze --imagefile myimages.txt
```

### Analyzing Images Without Dockerfiles

If you do not have a Dockerfile for a container that you wish to analyze, you can still analyze the image using the '--imagetype' option to anchore.  For example, if we have an unknown container image that exists on the local docker host with image ID '96eecaf1019a':

```
$ anchore analyze --image 96eecaf1019a --imagetype none
```

### Forcing Re-Analysis

When an image has been successfully analyzed, Anchore will not re-analyze an image if analyze is called again for the image itself unless any analyzer modules have changed, been added, or failed the last time they ran on a given image.  This helps save time when future images are analyzed that may contain previously analyzed images in their family tree.  If you wish to re-analyze an image explicitly (for example, if you add your own analyzer modules, or if you used the incorrect Dockerfile the first time the image was analyzed), you can use the '--force' option:

```
$ anchore analyze --force --image devgood --dockerfile ~/devgood/Dockerfile
```

## Next Steps

Now that Anchore has built up a database of both Anchore base images and your own application images, you can move on to perform queries, and use the anchore 'gate' mechanism to apply policies and evaluate the status of analyzed images.

