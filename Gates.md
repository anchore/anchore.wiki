_FIXME: this needs some work in terms of concept, terminology, etc._

Gates are a way to enforce policies applied to containers. This functionality allows you to integrate Anchore into your CI/CD workflow and make automated decisions based on the results of Anchore container image analysis. Gate policies can include things like file content changes, properties of Dockerfiles, presence of known vulnerabilities, and can be extended though creation of your own gate modules.  Each gate module has a top level name (we refer to this as simply the 'gate'), and can omit an aribtrary number of 'triggers' which indicate different events that are found by the gate when applied to a container image.  Finally, a gate policy is fully described by tuple - gate, trigger, action, and params.  The general sentence that describes what anchore does when evaluating a container image with gates is:

```
gate G1 has omitted triggers T1, and T2 when applied to the input container.  evaluating policy P1 (G1:T1:A1:P1) against the gate output results in suggested action A1.
```

Filling in those variables, we could say for example:

```
gate PKGDIFF has omitted triggers PKGADD, and PKGDEL when applied to the input container.  evaluating policy P1 (PKGDIFF:PKGADD:STOP:none) against the gate output results in suggested action STOP.
```

## Gates and Policies

Anchore ships with a set of gates that are ready to use, along with a default policy set that will be evaluated whenever anchore is called with the 'gate' command.  For example, the current list of Anchore gates follows:

```
PKGDIFF - This gate omits triggers if the image is found to have added, removed, or installed a different version of a package from the container image it was derived from (i.e. base image).
DOCKERFILECHECK - This gate omits triggers about items found in the container image's Dockerfile
SUIDDIFF - This gate omits triggers if the image container SUID files that have been added, removed, or are different from the container image it was derived from (i.e. base image)
ANCHORESEC - This gate omits triggers if installed packages are found to have known CVE vulnerabilities with fixes available.
```

To review the full list of gates and triggers, along with descriptions of triggers and what they mean, inspect the 'anchore_gates.policy' file that is by default installed in your '~/.anchore/conf/' directory after running anchore for the first time.

To run the anchore gates evaluate the default policy to just a particular image, run:

```
$ anchore gate --image ubuntu
2fa927b5cdd3: evaluating policies ...
2fa927b5cdd3: evaluated.
+--------------+---------------+-------+---------+-------------+------------+
|   ImageID    |    Repo/Tag   |  Gate | Trigger | CheckOutput | GateAction |
+--------------+---------------+-------+---------+-------------+------------+
| 2fa927b5cdd3 | ubuntu:latest | FINAL |  FINAL  |             |     GO     |
+--------------+---------------+-------+---------+-------------+------------+
```

To run the anchore gates against multiple images, create a file that contains a list of container images and use the '--imagefile' parameter instead of the '--image' parameter:

```
$ cat ~/myimages.txt
devgood 
devbad 

$ anchore gate --imagefile ~/myimages.txt
db688f102aeb: evaluating policies ...
db688f102aeb: evaluated.
89fbcb00e7a2: evaluating policies ...
89fbcb00e7a2: evaluated.
+--------------+----------------+-----------------+---------+-------------------------+------------+
|   ImageID    |    Repo/Tag    |       Gate      | Trigger |       CheckOutput       | GateAction |
+--------------+----------------+-----------------+---------+-------------------------+------------+
| 89fbcb00e7a2 | devgood:latest |     PKGDIFF     |  PKGADD |  Package has been added |    WARN    |
|              |                |                 |         |  to image since base -  |            |
|              |                |                 |         |           wget          |            |
...
...
| db688f102aeb | devbad:latest  | DOCKERFILECHECK |  NOTAG  |  'FROM' container does  |    STOP    |
|              |                |                 |         |    not specify a non-   |            |
|              |                |                 |         |  latest container tag - |            |
|              |                |                 |         |       FROM centos       |            |
...
...
```

## Specifying Per-Image Gate Policies

To edit the recommended actions that are generated when applying policy to gates for an individual image, run the following command which will open up an editor in your terminal (can be overridden by setting the EDITOR environment variable), and alter the action that should be generated for each gate/trigger.

```
$ anchore gate --image ubuntu --editpolicy
<editor opens with a list of current policies>
```

The format is a simple colon-separated list. The first column is the name of the gate. The second column is the trigger within the gate, and the third column is the suggested action based on the result of the trigger.

* **STOP:** this action should be used to stop the image from being promoted to production. If this severity is reported, the CI/CD process should not continue.
* **WARN:** this action is used to warn the administrator that something may be out of compliance, but not severely enough to stop production. It should be used to indicate that a problem needs to be resolved at some point, but that the CI/CD process should continue.
* **GO:** this action means that the gate is open and the CI/CD process should continue.

It is important to note that the anchore command-line tool will not change its behavior based on the action that you specify for each gate/trigger.  These actions are intended for use by any external tooling in your pipeline that is reponsible for determining the fitness of a container as it moves along from being built to ultimately being deployed.  Also note that the result of some gates are static (if a given container image ID has added a package, that trigger will not change until the container is rebuilt, at which point it will be re-analyzed and a new image ID will have been generated), but some gates output may change as conditions are updated (for example, the ANCHORESEC gate may not trigger today, but tomorrow a new CVE may have been published and the gate will start to emit a VULN trigger).  Because of this, you can use the anchore gate command as a 'gate' in your CI/CD pipeline, but you can also use the anchore gate command out-of-band to periodically re-check container images that have previously passed through the gates.

As with all other anchore commands, that gate command can be called with '--json' or '--plain' for use in an automated environment that needs to parse the output and make decisions based on the anchore gate results.


## Whitelisting

There may be times when anchore is generating a STOP/WARN action after applying an image's policy to the output of the executed gates, but you may temporarily wish to omit a particular gate/trigger from the result of the 'anchore gate' command.  Anchore includes an option that lets you control the output at a fine level, per container image:

```
$ anchore gate --image devbad --whitelist
<opens an editor>
```

As long as there are current STOP or WARN actions being triggered, you will see output in your editor where each line is a JSON string that describes the triggered action, for example:

```
{"action": "STOP", "output": "Dockerfile exposes port 80 which is not in policy file ALLOWEDPORTS list", "trigger": "EXPOSE", "check": "DOCKERFILECHECK", "imageId": "db688f102aeb33f316cd8d38a70423091a1c12942e641f2c450029d6d58d48b9"}
```

If you wish to temporarily (or permanently) silent this particular policy evaluation result, simply comment the line out by placing a '#' in front of the line, and save the file:

```
#{"action": "STOP", "output": "Dockerfile exposes port 80 which is not in policy file ALLOWEDPORTS list", "trigger": "EXPOSE", "check": "DOCKERFILECHECK", "imageId": "db688f102aeb33f316cd8d38a70423091a1c12942e641f2c450029d6d58d48b9"}
```

Now, when you run 'anchore gate --image devbad', you will no longer see this particular policy evaluation result in the output, nor will the final gate action be effected by this trigger.

## Next Steps

Anchore has been designed for the inclusion of your own gates and policies for use within the framework.  To learn more about how to create your own gates and policies, see [[Developing Anchore Modules| Anchore-Module-Dev]].