## Introduction

This document will outline the steps to deploy Anchore’s open source project with Jenkins to add analytics, compliance and governance to your CI/CD pipeline.

Anchore has been designed to plug seamlessly into the CI/CD workflow.

A developer commits code into the source code management system. This change triggers Jenkins to start a build which creates a container image.

In the typical workflow this container image is then run through automated testing. If an image does not meet your organization’s requirements for security or compliance then it makes little sense to invest the time required to perform automated tests on the image, it would be better to “learn fast” by failing the build and returning the appropriate reports back to the developer to allow the issue to be addressed.

[[images/jenkins/image_1.png]]

Anchore has published a plugin for Jenkins which, along with Anchore’s open source engine or Enterprise offering, allows container analysis and governance to be added quickly into the CI/CD process.

## Getting Started

Before getting started, one of two plugin operating 'modes' must be selected.  Selecting a mode will configure the plugin to either use a direct anchore scanner (which must be installed on each Jenkins worker node), or a second mode which configures the plugin to interact with the anchore engine service API (where the anchore engine has been installed with its service API accessible from the worker nodes).  Depending on which mode you select, the initial configuration/usage will differ.

### Anchore Engine Mode (recommended)

In this mode, the usage model generally conforms to the following flow:

1) A Jenkins job will build a container image, and push the image to a registry that is pre-configured in the anchore engine service (see pre-requisites below)
2) The anchore build step will interact with the anchore engine by 'adding' the image (which instructs the anchore engine to pull the image from the registry), and then performing a policy evaluation check on the image.  The build step can optionally be configured to fail the build if the policy evaluation results in a 'STOP' action.
3) the plugin will store the resulting policy evaluation results with the job, for later inspection/review

If you wish to use this mode, continue reading the installation/usage guide linked below:

[[Anchore Jenkins Engine Mode]]

### Anchore Local Mode

In this mode, the usage model generally conforms to the following flow:

1) A Jenkins job will build a container image on some worker node, and the name of the locally available image is written to a file (default anchore_images)
2) The anchore build step will read the images from the anchore_images file and perform analysis/policy evaluation, by calling out to a locally running container with anchore pre-installed (see pre-requisites in the guide linked below).  The build step can optionally be configured to fail the build if the policy evaluation results in a 'STOP' action.
3) The plugin will store the resulting policy evaluation and image query results with the job, for later inspection/review

If you wish to use this mode, continue reading the installation/usage guide.

[[Anchore Jenkins Local Mode]]