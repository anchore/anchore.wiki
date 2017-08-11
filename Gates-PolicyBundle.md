## Policy Bundles

As of version 1.1.4, anchore now supports a format for specifying, in a single JSON document, a full compliment of policies, whitelists and mapping rules that can be defined to 'match' a specified policy/whitelist to images, based on their registry, repository and tag names.  The latest policy bundle schema can be located [[here|https://github.com/anchore/anchore/blob/master/anchore/schemas/anchore-bundle.schema]].

The evaluation methodology and policy concepts are the same as the other/previously supported bundle format (see [[Original Policy/Whitelist|Gates-Original]] for more details), with the benefit of using policy bundles being threefold:

* Single document that contains a collection of policies, whitelists, and mapping rules that are applied using 'anchore gate --image <yourimage> --run-bundle'
* Ability to include both a custom whitelist (which can be mapped to a specific/collection of images based on a defined mapping rule) as well as a global whitelist which can be set up to apply to all images
* Ability to create, edit and test a policy bundle using the graphical policy editor feature on https://anchore.io, and synchronize (download) your custom policy bundle with anchore on-prem using the 'anchore policybundle sync' command.  Note that the graphical editor is a paid-for feature on https://anchore.io, but that the anchore tool can always be supplied a custom created policy bundle file that can be created without the use of the graphical editor, and that anchore comes with a default bundle that is used by default.

An anchore policy bundle has three top-level items which are described in more detail in their respective sections (Policies, Whitelists, Mappings), below.  


### Quickstart

If you just want to get started by looking at an example, you can review the default policy bundle that ships with anchore [[here|https://github.com/anchore/anchore/blob/master/anchore/conf/anchore_default_bundle.json]].  

To use the default policy bundle that ships with anchore, the command should be invoked like so:

```
# anchore gate --image alpine:latest --run-bundle
evaluating tag: alpine:latest
665ffb03bfaea7d8b7472edc0a741b429267db249b1fcead457886e861eae25f: evaluating policies...
665ffb03bfaea7d8b7472edc0a741b429267db249b1fcead457886e861eae25f: evaluated.
665ffb03bfae: evaluated.
Image=alpine:latest BundleId=2170857d-b660-4b56-a1a7-06550bf02eb2 Policy=7dcbe180-2914-4723-89d4-20b6657f66eb Whitelists=[u'912937b6-05fb-472f-bfbe-834c3562f32d']
+--------------+-------------------------+-----------------+-------------+----------------------------+-------------+
| Image Id     | Repo Tag                | Gate            | Trigger     | Check Output               | Gate Action |
+--------------+-------------------------+-----------------+-------------+----------------------------+-------------+
| 665ffb03bfae | docker.io/alpine:latest | DOCKERFILECHECK | FROMSCRATCH | 'FROM' container is        | GO          |
|              |                         |                 |             | 'scratch' - (scratch)      |             |
| 665ffb03bfae | docker.io/alpine:latest | FINAL           | FINAL       |                            | STOP        |
+--------------+-------------------------+-----------------+-------------+----------------------------+-------------+

```

If you wish to create/modify and then provide your own bundle to anchore, the command can be invoked like so:

```
# anchore gate --image alpine:latest --run-bundle --bundlefile /tmp/myanchorepolicybundle.json 
evaluating tag: alpine:latest
665ffb03bfaea7d8b7472edc0a741b429267db249b1fcead457886e861eae25f: evaluating policies...
665ffb03bfaea7d8b7472edc0a741b429267db249b1fcead457886e861eae25f: evaluated.
665ffb03bfae: evaluated.
Image=alpine:latest BundleId=b8ddb177-fb99-44cd-be14-5dd2a0ee4a9f Policy=7dcbe180-2914-4723-89d4-20b6657f66eb Whitelists=[u'912937b6-05fb-472f-bfbe-834c3562f32d']
+--------------+-------------------------+-----------------+-------------+----------------------------+-------------+
| Image Id     | Repo Tag                | Gate            | Trigger     | Check Output               | Gate Action |
+--------------+-------------------------+-----------------+-------------+----------------------------+-------------+
| 665ffb03bfae | docker.io/alpine:latest | DOCKERFILECHECK | FROMSCRATCH | 'FROM' container is        | WARN        |
|              |                         |                 |             | 'scratch' - (scratch)      |             |
...
...
...

```

### Policies

Policy bundles contain a list of 'policy' elements, which are equivalent to the original policy file information.  That is, they contain a list of anchore gate, trigger, action, and parameter tuples that are by anchore to trigger (and associated action) if the tuple matches its condition given an input image.  The format of a 'policy' element in the policy bundle looks like so:

```
"policies": [
        {
            "comment": "",
            "rules": [
                {
                    "action": "STOP",
                    "gate": "ANCHORESEC",
                    "trigger": "VULNCRITICAL",
                    "params": [

                    ],
                    "id": "6a8d5611-11f8-4b0d-ab26-fa94758316d2"
                }
            ],
            "version": "1_0",
            "id": "faaa61f3-f08e-42dd-9e44-1a3c5131aacd",
            "name": "mypolicy1"
        },
        ...
        ...
```

### Whitelists

Similarly, policy bundles also contain a list of 'whitelist' elements, which are equivalent to the original 'global whitelist' files that allow you to tell anchore to flag triggered policy events as 'whitelisted' (ignored by the final action calculation, and hidden from view by default unless the '--show-whitelisted' option is supplied to anchore at evaluation time).  The format of a 'whitelist' item looks like so:

```
    "whitelists": [
        {
            "comment": "",
            "items": [
                {
                    "gate": "ANCHORESEC",
                    "id": "82b8eba0-bc8c-4716-8e6f-5909b597f9ed",
                    "trigger_id": "CVE-2017-8804+libc-bin"
                },
                {
                    "gate": "ANCHORESEC",
                    "id": "8687d808-bd0e-4d34-84f9-d9809c528cf7",
                    "trigger_id": "CVE-2016-2779+libblkid1"
                }
            ],
            "version": "1_0",
            "id": "6db7a75e-f451-45a1-8781-37b5dea7dffb",
            "name": "mywhitelist1"
        },
        ...
        ...
```

### Mappings

Finally and importantly, a policy bundle contains an ordered list of 'mapping' elements, which are used to specify a map between an image name (specified by its registry, repository, and tag tuple) with a single policy (by policy ID) and optionally one or more whitelists (by list of whitelist IDs).  The format follows, as an example of a mapping that will apply the above policy and whitelist to an image that matches any registry (denoted by the '*' wildcard), is in a repository 'alpine', and has any tag (denoted again by the '*' wildcard):

```
    "mappings": [
        {
            "name": "myalpinemapping1",
            "registry": "*",
            "repository": "alpine",
            "image": {
                "type": "tag",
                "value": "*"
            },
            "policy_id": "faaa61f3-f08e-42dd-9e44-1a3c5131aacd",
            "whitelist_ids": [
	      "6db7a75e-f451-45a1-8781-37b5dea7dffb"
            ],
            "id": "67555d19-4358-4f06-83a4-08d6a37a06f2"
        },
        {
            "name": "default",
            "registry": "*",
            "repository": "*",
            "image": {
                "type": "tag",
                "value": "*"
            },
            "policy_id": "7dcbe180-2914-4723-89d4-20b6657f66eb",
            "whitelist_ids": [
            ],
            "id": "5387c519-539f-4faa-aff5-aff379326761",

        }
]
```

Note that mapping entries are tested starting from the first mapping entry in the 'mappings' list, and the first match that is found will specify the policy/whitelists that are applied for the evaluation.  Thus, the list of mappings typically should end in a 'catch all' mapping rule (with '*' specified for registry, repository, and tag), otherwise a mapping may not be found for a given image during evaluation and thus no evaluation will take place.

The '*' wildcards can be used for the 'registry', 'repository' and 'tag:value' fields either as the sole string (just a '*' as in the default mapping above) or to specify a larger set of matches (for example, if we wanted to have the above myalpinemapping1 mapping element match against any repository off of the 'alpine' namespace, we would use the string 'alpine/*' as the 'repository' value)

### Using Policy Bundles

Anchore ships with a default policy bundle, which is located by default in '~/.anchore/conf/anchore_default_bundle.json', which is used by default.  You can also synchronize (download) a custom policy bundle that you have created on https://anchore.io using our graphical policy editor feature.

#### Using the default policy bundle

To run an anchore gate check using the default policy bundle, run:

```
# anchore gate --image alpine:latest --run-bundle
```

If you create your own policy bundle JSON file, you can supply the location to anchore:

```
# anchore gate --image alpine:latest --run-bundle --bundlefile /path/to/your/policybundle.json
```

All of the other gate options work when using policy bundles as well (--show-whitelisted, --show-triggerids, --json/--plain, etc.)

#### Synchronizing your Anchore.io policy bundle with anchore

If you are using the graphical policy editor feature on https://anchore.io, and have saved a custom bundle there, you can synchronize your bundle with anchore using the following commands.  By default, the downloaded policy bundle will be stored in '~/.anchore/policy/policymeta.json' and will override the default anchore policy bundle when you run a gate check with '--run-bundle'.  

```
# anchore login
(input your anchore.io username)
(input your anchore.io password)
# anchore policybundle sync
# anchore gate --image alpine --run-bundle
```

If you do not wish to store the synchronized bundle permanently, you can redirect the downloaded bundle to a file:

```
# anchore login
(input your anchore.io username)
(input your anchore.io password)
# anchore policybundle sync --outfile /path/to/yoursyncedbundle.json
# anchore gate --image alpine --run-bundle --bundlefile /path/to/yoursyncedbundle.json
```

If you have created a custom bundle yourself, and wish to import it as the default instead of downloading from anchore.io, you can specify the bundle to import  like so:

```
# anchore logout
# anchore policybundle sync --infile /path/to/your/custombundle.json
# anchore gate --image alpine --run-bundle
```

At any point in time, if you wish to review/save your currently installed policy bundle (whichever bundle will be used when you run 'anchore gate --image <image> --run-bundle), you can run the following which will output the entire bundle contents in a form usable for import:

```
# anchore --json policybundle show --detail
```

