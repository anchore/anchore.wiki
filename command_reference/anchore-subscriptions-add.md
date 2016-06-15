Usage
-----

```
anchore subscriptions add [OPTIONS] <repo or tag>

Adds the specified images/tags to the subscription. Tags are formatted as
docker image tags. Values are checked against the list of available tags
from the service. Run 'anchore subscriptions show' to get the list of
available options. Because of this, you must run an initial 'anchore sync
catalog' before subscription data is available.

Duplicate entries are prevented and will not result in an error, but will
be discarded.

Tag/repo examples: ubuntu, centos:7, nginx:latest
```

### Options

Name | Description
---- | -----------
`--help` | Show this message and exit.
