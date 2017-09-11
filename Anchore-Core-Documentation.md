Anchore consists of two parts that can be used independently or in concert: a web application hosted by Anchore Inc., and a suite of open source on-premise API services and command-line tools. The web application selects and analyzes popular container images from DockerHub and other sources, and provides this metadata as a service to the on-premise tools.

With these tools, you can perform a number of different kinds of queries on your container environment. You can search for the existence of packages, examine changes to files and package status, view security vulnerabilities that may impact your environment, etc.

This document describes the anchore analysis scanner (with a basic CLI) tool that can be used on its own - if you are looking to deploy anchore as a centralized, API accessible service, please start with the [Anchore Engine](https://github.com/anchore/anchore-engine) page to get started.  Note that the Anchore Engine uses the software in this repository as a dependency, so if you're deploying anchore as a service there is no need to install the software described in this guide.

Anchore has been designed to integrate transparently with typical developer workflows, and plug seamlessly into Continuous Integration/Continuous Deployment workflows. The concept of "gates" allows you to control which container images are allowed to be promoted into staging or production environments, based on a wide variety of conditions.

* [[Installation|Installing-Anchore]] - Learn how to install Anchore from packages, pip, source, pre-built containers, and via jenkins plugin.
* [[Getting Started|Getting-Started]] - Learn some basic Anchore concepts and operation.
* [[Analyzing Container Images|Analyzing-Container-Images]] - Learn how to use Anchore to analyze your own application containers.
* [[Applying Policy Gates|Gates]] - Learn about Anchore's "gate" concept.
* [[Querying Container Images|Example-Queries]] - Many example query commands along with description and output. 
* [[Developing Anchore Modules| Developing-Anchore-Modules]] - Learn how to create your own Anchore modules.
* [[Command Reference|Command-Reference]] - Command Reference Guide

To get in touch with us regarding contributions or help with Anchore tools, please go to [[Contact Anchore|Contact-Anchore]] page.