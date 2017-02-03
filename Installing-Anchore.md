The Anchore command-line tools are written in Python and can be installed and used in a variety of different environments.  Please review the [system requirements](#system-requirements) and [pre-requisites](#pre-requisites) before installing, and then choose the right installation method for you:

* [Distro packages (RPM, DPKG)](#from-distro-packages)
* [PIP (Python Package Index)](#from-pip)
* [Pre-built containers](#with-containers)
* [Anchore Jenkins plugin](#with-jenkins). 

## System Requirements

Anchore requires a Linux system running Docker. Tested Linux distributions include:

* CentOS 7, Docker >= 1.11
* Ubuntu 15.10, Docker >= 1.11
* Ubuntu 16.04, Docker >= 1.11

Other versions and distributions may work as well, if all of the required dependencies are available. The Anchore command-line tools currently must be run as the root user on a Docker host.

## Pre-requisites

Before installing the Anchore command-line tools themselves, you will need to prepare your host by installing Docker and for CentOS 7 hosts, you must enable the EPEL repository:

### CentOS 7

* Install Docker: 
```
yum install docker
service docker start
```
or, if you would prefer to run the latest version of docker, follow the instruction here: https://docs.docker.com/engine/installation/linux/centos/

* Install EPEL:
```
yum install epel-release
```

### Ubuntu 15.10 and 16.04

* Install Docker
```
apt-get update
apt-get install docker.io
```
or, if you would prefer to run the latest version of docker, follow the instruction here: https://docs.docker.com/engine/installation/linux/ubuntulinux/

## Installation

There are several ways to install the Anchore command-line tools: from distro packages (RPM/DPKG), from pip, from source, from pre-built containers, or using the jenkins plugin.  The sections below walk through the simple steps to install Anchore on your systems. The easiest way is to install the Anchore distro packages:

### From distro packages

CentOS 7:
```
yum install http://repo.ancho.re/anchore/1.1/centos/7/noarch/anchore-release-1.1.0-1.el7.centos.noarch.rpm
yum install anchore
```

Ubuntu 16.04:
```
apt-get update
apt-get install apt-transport-https
wget -O - https://repo.ancho.re/anchore/ubuntu/conf/anchore.gpg.key|apt-key add -
echo "deb https://repo.ancho.re/anchore/ubuntu xenial main" > /etc/apt/sources.list.d/anchore.list
apt-get update
apt-get install python-anchore
```

That's it, you're done!

If you prefer to install directly from pip or from a source checkout, see below.

### From pip

CentOS 7:

```
yum install epel-release
yum install python-pip rpm-python dpkg
pip install anchore
```

Ubuntu 16.04/15.10:
```
apt-get install python-pip python-rpm yum
pip install anchore
```

The official Anchore PIP page is [here.](https://pypi.python.org/pypi/anchore/)

### From Source

This will install the Anchore command-line tools for the current user only.

```
git clone https://github.com/anchore/anchore
cd anchore
pip install --user --upgrade .
```

The official Anchore source code page is in github, [here.](https://www.github.com/anchore/anchore/)

### With containers

There are several containers hosted in dockerhub with Anchore pre-installed.  For the latest list, you can visit https://hub.docker.com/u/anchore/

* Anchore CLI latest versioned (stable or release candidate):

```docker pull anchore/cli:latest```

* Anchore CLI specific version (ex: "vers" == "1.1.0"):

```docker pull anchore/cli:<vers>```

* Anchore CLI dev head (latest code from github master):

```docker pull anchore/cli:dev```

Anchore container requires access to local docker host for analyzing images. Once any of these container images is available on your local system, pass the docker socket through to the container when it is run. :

```
docker run -d --name anchore_cli -v /var/run/docker.sock:/var/run/docker.sock anchore/cli:latest
```
Then, you can run any anchore command as normal, prefixing with 'docker exec anchore_cli' to run the anchore command within the previously started anchore container:

```
docker exec anchore_cli anchore --help
```

The official Anchore page in dockerhub is [here.](https://hub.docker.com/r/anchore/cli/)

### With Jenkins

Anchore is available as a Jenkins plugin and can be used for CI testing with your existing or new Jenkins projects. It can be installed from the web UI of any running Jenkins installation, go to 'Manage Jenkins->Manage Plugins->Available' and look for 'Anchore Container Image Scanner Plugin'. For more information about how to get started with the Jenkins plugin, see official Anchore plugin page [here.](https://wiki.jenkins-ci.org/display/JENKINS/Anchore+Container+Image+Scanner+Plugin)

### Upgrade

When a new version of anchore is released, upgrading to the latest code is simple:

From packages:

```
yum update anchore
```
```
apt-get update
apt-get install python-anchore
```

From pip:

```
pip install --upgrade anchore
```

From a source checkout:

```
git clone https://github.com/anchore/anchore
cd anchore
pip install --user --upgrade .
```

With containers:

```
docker pull anchore/cli:latest
docker pull anchore/cli:dev
```

With Jenkins, when new plugin releases are available, you will be notified and guided though the upgrade via the jenkins plugin UI.

## Next Steps

Now that you have the Anchore command-line tools installed, go to the [[Getting Started|Getting-Started]] page to learn how to use them.