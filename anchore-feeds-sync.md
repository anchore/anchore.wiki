Usage
-----

```
anchore feeds sync [OPTIONS]

Sync (download) latest data for all subscribed feeds from the Anchore
service.
```

### Options

Name | Description
---- | -----------
`--since <unix timestamp>` | Force a feed sync from the given timestamp to today.
`--do-compact` | After syncing, process feed data to eliminate duplicate entries and store only latest data records
`--help` | Show this message and exit.
