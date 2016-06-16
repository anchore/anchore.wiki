The Anchore command-line tools are written in Python, and can be installed easily via PIP, the Python Package Index. Please review the system requirements before installing.

## System Requirements

Anchore requires a Linux system running Docker. Tested Linux distributions include:

* CentOS 7, Docker 1.11
* Ubuntu 15.10, Docker 1.11
* Ubuntu 16.04, Docker 1.11

Other versions and distributions may work as well, if all of the required dependencies are available. The Anchore command-line tools currently must be run as the root user on a Docker host.

## Installation

Before installing the Anchore command-line tools themselves, you will need to prepare your host by installing Docker and a few dependency packages:

### CentOS 7

* Install Docker: https://docs.docker.com/engine/installation/linux/centos/
* Install EPEL repo (for pip) and dependency packages
```
yum install https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm
yum install python-pip graphviz rpm-python dpkg
```

### Ubuntu 15.10 and 16.04

* Install Docker: https://docs.docker.com/engine/installation/linux/ubuntulinux/
* Install dependency pacakges
```
apt-get install python-pip graphviz python-rpm yum
```

### Install Anchore Command-line Tools

There are several ways to install the Anchore command-line tools: from the Python Package Index (PIP), or from source. The easiest way is to install from PIP:  

```
pip install anchore
```

That's it, you're done!

If you prefer to install directly from a source checkout, see below.

### From Source

This will install the Anchore command-line tools for the current user only.

```
git clone https://github.com/anchore/anchore
cd anchore
pip install --user --upgrade .
```

### Upgrade

When a new version of anchore is released, upgrading to the latest code is simple:

```
pip install --upgrade anchore
```

or, from a source checkout:

```
git clone https://github.com/anchore/anchore
cd anchore
pip install --user --upgrade .
```

## AWS Images

There is a public Amazon Web Services (AMI) image the has the Anchore tools pre-installed - after running this AMI and logging in via ssh, the steps in the [[Getting Started|Getting-Started]] can be executed right away.  The following lists the image AMI ID for each zone where the image is available:

```
US East 1 (N  Virginia) :  ami-6be32406
US West 1 (N. California) : ami-078dc867
US West 2 (Oregon) : ami-0ee2276e
EU Central 1 (Frankfurt) : ami-c515fcaa
```

## Getting Started

Now that you have the Anchore command-line tools installed, go to the [[Getting Started|Getting-Started]] page to learn how to use them.
