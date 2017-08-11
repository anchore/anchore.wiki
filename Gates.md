Gates are a way to enforce policies applied to containers. This functionality allows you to integrate Anchore into your CI/CD workflow and make automated decisions based on the results of Anchore container image analysis. Gate policies can include things like file content changes, properties of Dockerfiles, presence of known vulnerabilities, and can be extended through creation of your own gate modules.  Each gate module has a top level name (we refer to this as simply the 'gate'), and can emit an arbitrary number of 'triggers' which indicate different events that are found by the gate when applied to a container image.  Finally, a gate policy is fully described by the tuple - gate, trigger, action, and params.  The general sentence that describes what anchore does when evaluating a container image with gates is:

```
gate G1 has emitted triggers T1, and T2 when applied to the input container.  evaluating policy P1 (G1:T1:A1:P1) against the gate output results in suggested action A1.
```

Filling in those variables, we could say for example:

```
gate PKGDIFF has emitted triggers PKGADD, and PKGDEL when applied to the input container.  evaluating policy P1 (PKGDIFF:PKGADD:STOP:none) against the gate output results in suggested action STOP.
```

As of anchore version 1.1.4, there are two different policy formats that anchore supports.  The first is the same format that all versions of anchore from 1.0 on supports, in the form of files that contain a list of policy items and/or whitelisted items.  The second is a new format (called a policy bundle) which is a JSON document that contains policy items, whitelists, and mapping entries that can be used to associate policies and whitelists when matched against defined input image strings.  Select the appropriate section to learn more about how use either mechanism from the list below.  If you intend to use policy bundles, you should read the original documentation first, as most of the concepts and principles apply to both formats (they both share the same set of gates, triggers, actions, and whitelisting capabilities).

* [[Original Policy/Whitelist|Gates-Original]] - Use the original, file-based policy and whitelist file format
* [[Policy Bundles|Gates-PolicyBundle]] - Use the new (as of anchore version 1.1.4) JSON policy bundle format

