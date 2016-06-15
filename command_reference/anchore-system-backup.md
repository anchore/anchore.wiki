Usage
-----

```
anchore system backup [OPTIONS] OUTPUTDIR

Backup the Anchore data locally to a tarball. Will result in a backup file
with the name: anchore-backup-<date>.tar.gz

If the anchore configuration file specifies a different image_data_store
outside of the anchore_data_dir tree it will be backed up, but may require
manual intervention on restore. Backup includes the configuration files as
well as data files. Backup does *not* include docker images themselves.
```

### Options

Name | Description
---- | -----------
`--help` | Show this message and exit.
