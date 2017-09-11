## Requirements:

This guide presumes the following prerequisites have been met:

* Jenkins 2.x running on a virtual machine or physical server
* Anchore’s Jenkins plugin can work with single node installations or installations with multiple worker nodes.
* The [Anchore-Engine](https://github.com/anchore/anchore-engine) has been installed and has its service API accessible by the Jenkins workers.

Notes:

* Any registries that your build steps push images to must be added to the Anchore Engine service, to enable the service to pull built images.  The lightweight [Anchore Engine CLI](https://github.com/anchore/anchore-cli) tool can be installed on any laptop/client to set up and verify your Anchore Engine setup and configuration prior to pointing this plugin at the service.

## Step 1: Install the Anchore plugin.

The Anchore plugin has been published in the Jenkins plugin registry and is available for installation on any Jenkins 
server.

From the main Jenkins menu select Manage Jenkins

[[images/jenkins/image_2.png]]

Next select Manage Plugins

[[images/jenkins/image_3.png]]

Click on the Available tab and scroll down to select “Anchore Container Image Scanner Plugin” and click on “Install without restart”.

[[images/jenkins/image_4.png]]

## Step 4: Configure Anchore Plugin.

From the Manage Jenkins menu select Configure System.

[[images/jenkins/image_5.png]]

Scroll down to the Anchore Configuration section.

_Enable Anchore Scanning_ should be checked, _Engine Mode_ should be selected under _Anchore Plugin Mode_.

Enter the Anchore Engine endpoint, username (admin) and password.  If you have installed the Anchore Engine with TLS and are not using a self-signed certificate, you may choose to check the _Verify SSL_ option at this time.

[[images/jenkins/image_17.png]]

Click on the Apply button and these changes will be saved.

At this point the Anchore plugin is configured on Jenkins and is available to be added to any project.
 
## Adding Anchore Analysis to a Jenkins project.

We will now add an extra build step to an existing Jenkins project to perform container inspection and analysis.

I have an existing project that already builds a container for my project.

In this project the container is built using a simple _execute shell_ build step.

[[images/jenkins/image_18.png]]

This project includes a simple Dockerfile in the project’s workspace and as part of the build step a unique tag is constructed based on the current date and time. The next line shows that after the container is built, it must be pushed to a registry in order for anchore-engine to access/pull the image.

We will add one extra line to the build step which will create a file called anchore_images in the project workspace.

[[images/jenkins/image_19.png]]

The anchore_images file contains a line for each image that should be scanned.

The line has two entries: the image repo:tag and the path to the Dockerfile.

For example:

```
myapp:10301511102006 /path/to/my/Dockerfile
```

If the Dockerfile is part of the project’s workspace then the `${WORKSPACE}` environmental variable provides a convenient way to specify the full directory path.

Next we need to add a build step to call the Anchore analysis and inspection phase:

Click on _Add Build Step_ and select Anchore Container Image Scanner

[[images/jenkins/image_20.png]]

After selecting the Anchore Container Image Scanner entry a new dialog will be displayed.

Leave all options as default and save the Project. After the initial build we will cover the other options in more detail.

You are now ready to build your project.

[[images/jenkins/image_11.png]]

Once the build has completed you will  either be presented with a failed build or a successful build.

In the first example the build has successfully completed and the developer will most likely continue on without looking at the output of Anchore’s analysis.

[[images/jenkins/image_21.png]]

In the next example the build has failed because Anchore policy evaluation module concluded that the build would violate the organization’s policies.

At the bottom of the build report you can see a new option Anchore Report which will allow the developer to view details of the build and policy evaluation.

[[images/jenkins/image_22.png]]

Clicking on the Anchore report brings up detailed information about the evaluation of the policy.

[[images/jenkins/image_23.png]]

Here we can see a number of warnings but at the bottom we can see a High level CVE vulnerability that triggered the build to fail.

An Anchore policy uses the concept of Gates which are tests that are performed on the image. A gate can output one of 3 actions “GO”, “WARN” and “STOP”.

By default the Anchore plugins will fail a build on a STOP result, however that can be overridden in the configuration of the Anchore build step.

The policy/evaluation that is performed during this stage is the one that you have configured into your Anchore Engine installation - for more information about customizing policies with Anchore Engine, please refer to the [Anchore Engine](https://github.com/anchore/anchore-engine) project page and documentation.

This is a simple example of what can be done with Anchore’s Jenkins plugin and the Anchore Engine open source service, where a simple CVE scan can now be added for free to every image that you are building in Jenkins. But this simple level of scanning address just the tip of the iceberg, an image may contain no operating system packages with known vulnerabilities but may still be insecure, mis-configured or in some other way out of compliance.
