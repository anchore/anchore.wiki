Gates are a way to enforce policies applied to containers. This functionality allows you to integrate Anchore into your CI/CD workflow and make automated decisions based on the results of Anchore container image analysis. Gate policies can include things like file content changes, properties of Dockerfiles, presence of known vulnerabilities, and can be extended through creation of your own gate modules.  Each gate module has a top level name (we refer to this as simply the 'gate'), and can emit an arbitrary number of 'triggers' which indicate different events that are found by the gate when applied to a container image.  Finally, a gate policy is fully described by the tuple - gate, trigger, action, and params.  The general sentence that describes what anchore does when evaluating a container image with gates is:

```
gate G1 has emitted triggers T1, and T2 when applied to the input container.  evaluating policy P1 (G1:T1:A1:P1) against the gate output results in suggested action A1.
```

Filling in those variables, we could say for example:

```
gate PKGDIFF has emitted triggers PKGADD, and PKGDEL when applied to the input container.  evaluating policy P1 (PKGDIFF:PKGADD:STOP:none) against the gate output results in suggested action STOP.
```

## Gates and Policies

Anchore ships with a set of gates that are ready to use, along with a default policy set that will be evaluated whenever anchore is called with the 'gate' command.  To get a list of all currently installed gates along with the list of triggers that each gate supports, run the following command:

```
# anchore gate --show-gatehelp
```

A short snippet of output from the above command follows:

```
# anchore gate --show-gatehelp
ANCHORESEC:
  VULNCRITICAL:
    description: triggers if a vulnerability of CRITICAL severity is found
    params: none
  VULNHIGH:
    description: triggers if a vulnerability of HIGH severity is found
    params: none
...
...
DOCKERFILECHECK:
  EXPOSE:
    description: triggers if Dockerfile is EXPOSEing ports that are not in ALLOWEDPORTS,
      or are in DENIEDPORTS
    params: ALLOWEDPORTS,DENIEDPORTS
  FROMSCRATCH:
    description: triggers the FROM line specified "scratch" as the parent
    params: None
...
...
SUIDDIFF:
  SUIDFILEADD:
    description: triggers if the evaluated image has a file that is SUID and the base
      image does not
    params: none
```

To run the anchore gates against a particular image, run:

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

## Using FINAL Action

The gate command will output useful information to the screen for review, including a special 'FINAL' gate/trigger/action row that shows the highest level action (STOP > WARN > GO) for the complete set of gate output. In addition to being displayed visually, the command will also adjust its exit code based on the FINAL action that is determined:

- FINAL action GO - exit code 0
- FINAL action WARN - exit code 2
- FINAL action STOP - exit code 1
- gate command failed to execute - exit code 1

As with all other anchore commands, that gate command can also be called with '--json' or '--plain' for use in an automated environment that prefers to parse the output and make decisions based on the anchore gate results rather than relying on the exit code alone.

## Specifying Per-Image Gate Policies

By default, anchore the triggers omitted by anchore gates will be evaluated against a default policy that ships with anchore, located in ~/.anchore/config/anchore_gate.policy.  In order to customize policies that are evaluated, you can either edit and store a custom policy for any given image, or you can specify a policy on the command-line during gate invocation.

The format is a simple colon-separated list. The first column is the name of the gate. The second column is the trigger within the gate, and the third column is the suggested action based on the result of the trigger.

* **STOP:** this action should be used to stop the image from being promoted to production. If this severity is reported, the CI/CD process should not continue.
* **WARN:** this action is used to warn the administrator that something may be out of compliance, but not severely enough to stop production. It should be used to indicate that a problem needs to be resolved at some point, but that the CI/CD process should continue.
* **GO:** this action means that the gate is open and the CI/CD process should continue.

It is important to note that the anchore command-line tool will not change its behavior based on the action that you specify for each gate/trigger.  These actions are intended for use by any external tooling in your pipeline that is responsible for determining the fitness of a container as it moves along from being built to ultimately being deployed.  Also note that the result of some gates are static (if a given container image ID has added a package, that trigger will not change until the container is rebuilt, at which point it will be re-analyzed and a new image ID will have been generated), but some gates output may change as conditions are updated (for example, the ANCHORESEC gate may not trigger today, but tomorrow a new CVE may have been published and the gate will start to emit a VULN trigger).  Because of this, you can use the anchore gate command as a 'gate' in your CI/CD pipeline, but you can also use the anchore gate command out-of-band to periodically re-check container images that have previously passed through the gates.

### Edit and Store a Policy 

To edit the recommended actions that are generated when applying policy to gates for an individual image, run the following command which will open up an editor in your terminal (can be overridden by setting the EDITOR environment variable), and alter the action that should be generated for each gate/trigger.

```
$ anchore gate --image ubuntu --editpolicy
<editor opens with a list of current policies>
```

Other stored image policy management options include '--rmpolicy' which will delete the stored policy and revert the policy for the image back to the anchore default, and '--listpolicy' which will output the currently stored policy for a given image.

### Specify a Policy on the Command-line

At any time, you can create a stand-alone policy file (formatted as described above) and pass it to anchore on the command-line, which will override both the default anchore policy and any policy that is stored per-image.  Once you have created a policy file, you can evaluate it with the following command:

```
# ls ./mypolicyfile.txt
mypolicyfile.txt
# anchore gate --image ubuntu --policy ./mypolicyfile.txt
<normal anchore gate output>
```

If you wish to store a policy permanently for a given image, you can use the '--updatepolicy <policyfile>' option to read a policy from a file and store it as the policy for the specified image.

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

Anchore has been designed for the inclusion of your own gates and policies for use within the framework.  To learn more about how to create your own gates and policies, see [[Developing Anchore Modules| Developing-Anchore-Modules]].