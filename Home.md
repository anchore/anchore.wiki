***** NOTICE *****

Anchore CLI versions < 1.1.1 may produce duplicate CVE results in the output of the cve-scan and cve-scan-simple queries, as well as the ANCHORESEC gate.  To ensure the most accurate CVE results from anchore, please upgrade anchore to version >= 1.1.1

***** END NOTICE *****

Anchore is a set of tools to provide visibility, transparency, and control of your container environment. It consists of two parts: a web service hosted by Anchore Inc., and a set of open source command-line query tools. The hosted service selects and analyzes popular container images from DockerHub and other sources, and provides this metadata as a service to the on-premise command-line tools.

With these tools, you can perform a number of different kinds of queries on your container environment. You can search for the existence of packages, examine changes to files and package status, view security vulnerabilities that may impact your environment, etc.

Anchore has been designed to integrate transparently with typical developer workflows, and plug seamlessly into Continuous Integration/Continuous Deployment workflows. The concept of "gates" allows you to control which container images are allowed to be promoted into staging or production environments, based on a wide variety of conditions.

* [[Installation|Installing-Anchore]] - Learn how to install Anchore from packages, pip, source, pre-built containers, and via jenkins plugin.
* [[Getting Started|Getting-Started]] - Learn some basic Anchore concepts and operation.
* [[Analyzing Container Images|Analyzing-Container-Images]] - Learn how to use Anchore to analyze your own application containers.
* [[Applying Policy Gates|Gates]] - Learn about Anchore's "gate" concept.
* [[Querying Container Images|Example-Queries]] - Many example query commands along with description and output. 
* [[Developing Anchore Modules| Developing-Anchore-Modules]] - Learn how to create your own Anchore modules.
* [[Command Reference|Command-Reference]] - Command Reference Guide

To get in touch with us regarding contributions or help with Anchore tools, please go to [[Contact Anchore|Contact-Anchore]] page.
