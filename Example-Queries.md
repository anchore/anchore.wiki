# Anchore Example Queries

Anchore ships with a number of query modules that can be used to inspect analyzed container images, ranging from file level through to characteristics like known CVE vulnerabilities against installed packages.  In this document, we show examples of these queries.  Note that we're showing the default output format (table), but you can request JSON or plaintext output by passing in the 'anchore --json ...' and 'anchore --plain ...' options, respectively.

As the list of query modules grows, you can always get the latest list of available queries by running the 'anchore explore query' command.

```
# anchore explore query
+-----------------+---------------------------------------------------------+
|      Query      |                        HelpString                       |
+-----------------+---------------------------------------------------------+
|  has-gateaction |  params: <STOP|WARN|GO> ... help: use 'all' to show all |
|                 |                       gateactions                       |
|   has-package   |    params: <package> <package> ... help: search input   |
|                 |      image(s) for specified <package> installations     |
|    list-files   |  params: <directory> <directory> ... help: use 'all' to |
|                 |                      show all files                     |
|  list-packages  |   params: <package string> <package string> ... help:   |
|                 |  search for packages matching <package string>, or use  |
|                 |                'all' to show all packages               |
| show-file-diffs | params: <image ID to compare to> <another image ID> ... |
|                 |    help: use 'base' for comparison against base image   |
|  show-pkg-diffs | params: <image ID to compare to> <another image ID> ... |
|                 |      help: use 'base' to compare against base image     |
|   base-status   |  params: <base image ID> <base image ID> ... help: use  |
|                 |             'all' to show all base image IDs            |
| common-packages |  params: <base image ID> <base image ID> ... help: use  |
|                 |             'all' to show all base image IDs            |
|     cve-scan    |  params: <Low|Medium|High|Critical|Unknown|Negligible>  |
|                 |   <another level> ... help: use 'all' to scan for all   |
|                 |                     severity levels                     |
+-----------------+---------------------------------------------------------+
```

## File Queries


This query lists all files that are in the ubuntu container image, along with the file permissions.

```
# anchore explore --image ubuntu query list-files all
+--------------+---------------+-----------------------------+------------+
|   ImageID    |    Repo/Tag   |             File            | Permission |
+--------------+---------------+-----------------------------+------------+
| 2fa927b5cdd3 | ubuntu:latest |          ./bin/bash         | -rwxr-xr-x |
| 2fa927b5cdd3 | ubuntu:latest |          ./bin/cat          | -rwxr-xr-x |
| 2fa927b5cdd3 | ubuntu:latest |         ./bin/chgrp         | -rwxr-xr-x |
| 2fa927b5cdd3 | ubuntu:latest |         ./bin/chmod         | -rwxr-xr-x |
| 2fa927b5cdd3 | ubuntu:latest |         ./bin/chown         | -rwxr-xr-x |
| 2fa927b5cdd3 | ubuntu:latest |           ./bin/cp          | -rwxr-xr-x |
| 2fa927b5cdd3 | ubuntu:latest |          ./bin/dash         | -rwxr-xr-x |
| 2fa927b5cdd3 | ubuntu:latest |          ./bin/date         | -rwxr-xr-x |
...
...
```

This query lists all files in /bin and /etc, within the ubuntu container image.

```
# anchore explore --image ubuntu query list-files /bin /etc 
+--------------+---------------+-----------------------------------------+------------+
|   ImageID    |    Repo/Tag   |                   File                  | Permission |
+--------------+---------------+-----------------------------------------+------------+
| 2fa927b5cdd3 | ubuntu:latest |                ./bin/bash               | -rwxr-xr-x |
| 2fa927b5cdd3 | ubuntu:latest |                ./bin/cat                | -rwxr-xr-x |
| 2fa927b5cdd3 | ubuntu:latest |               ./bin/chgrp               | -rwxr-xr-x |
| 2fa927b5cdd3 | ubuntu:latest |               ./bin/chmod               | -rwxr-xr-x |
...
...
| 2fa927b5cdd3 | ubuntu:latest |            ./etc/adduser.conf           | -rw-r--r-- |
| 2fa927b5cdd3 | ubuntu:latest |       ./etc/alternatives/awk.1.gz       | lrwxrwxrwx |
| 2fa927b5cdd3 | ubuntu:latest |          ./etc/alternatives/awk         | lrwxrwxrwx |
| 2fa927b5cdd3 | ubuntu:latest |     ./etc/alternatives/builtins.7.gz    | lrwxrwxrwx |
| 2fa927b5cdd3 | ubuntu:latest |           ./etc/alternatives/           | drwxr-xr-x |
| 2fa927b5cdd3 | ubuntu:latest |       ./etc/alternatives/nawk.1.gz      | lrwxrwxrwx |
| 2fa927b5cdd3 | ubuntu:latest |         ./etc/alternatives/nawk         | lrwxrwxrwx |
...
...
```

This query shows all file differences between the 'devgood' container image and its base image (ubuntu in this case).  The output will show if the MD5 checksums of the files are different, or will display 'NOTINSTALLED' if the file exists in one image or the other, but not both.

```
# anchore explore --image devgood query show-file-diffs base
+--------------+----------------+-----------+----------------------------+----------------------------+----------------------------+
|   ImageID    |    Repo/Tag    | CompareID |            File            |     InputImageFileMD5      |      CompareImageMD5       |
+--------------+----------------+-----------+----------------------------+----------------------------+----------------------------+
| 89fbcb00e7a2 | devgood:latest |    base   | ./etc/ssl/certs/9282e51c.0 |     DIRECTORY_OR_OTHER     |        NOTINSTALLED        |
| 89fbcb00e7a2 | devgood:latest |    base   | ./usr/share/doc/openssl/RE | 94487dad61d447fae5f8d9ca42 |        NOTINSTALLED        |
|              |                |           |          ADME.gz           |           f7b6a0           |                            |
| 89fbcb00e7a2 | devgood:latest |    base   | ./etc/ssl/certs/d16a5865.0 |     DIRECTORY_OR_OTHER     |        NOTINSTALLED        |
| 89fbcb00e7a2 | devgood:latest |    base   | ./etc/ssl/certs/9dbefe7b.0 |     DIRECTORY_OR_OTHER     |        NOTINSTALLED        |
| 89fbcb00e7a2 | devgood:latest |    base   | ./etc/ssl/certs/c491639e.0 |     DIRECTORY_OR_OTHER     |        NOTINSTALLED        |
| 89fbcb00e7a2 | devgood:latest |    base   | ./usr/share/ca-certificate | 0dfa268ce3e0c3e183f369b02e |        NOTINSTALLED        |
|              |                |           | s/mozilla/TC_TrustCenter_C |           ca2004           |                            |
|              |                |           |      lass_3_CA_II.crt      |                            |                            |
| 89fbcb00e7a2 | devgood:latest |    base   | ./usr/share/man/man1/opens | 9d0fb4760e7f298598ead8a329 |        NOTINSTALLED        |
...
...
```

## Package Queries

This query lists all packages installed in the ubuntu container image, along with the package version.

```
# anchore explore --image ubuntu query list-packages all
+--------------+---------------+--------------------------+------------------------------+
|   ImageID    |    Repo/Tag   |         Package          |           Version            |
+--------------+---------------+--------------------------+------------------------------+
| 2fa927b5cdd3 | ubuntu:latest |         adduser          |      3.113+nmu3ubuntu4       |
| 2fa927b5cdd3 | ubuntu:latest |           apt            |        1.2.10ubuntu1         |
| 2fa927b5cdd3 | ubuntu:latest |        base-files        |          9.4ubuntu4          |
| 2fa927b5cdd3 | ubuntu:latest |       base-passwd        |            3.5.39            |
| 2fa927b5cdd3 | ubuntu:latest |           bash           |        4.3-14ubuntu1         |
| 2fa927b5cdd3 | ubuntu:latest |         bsdutils         |      1:2.27.1-6ubuntu3       |
| 2fa927b5cdd3 | ubuntu:latest |        coreutils         |        8.25-2ubuntu2         |
...
...
```

This query lists all packages installed in the ubuntu image that begin with the string 'sys'.

```
# anchore explore --image ubuntu query list-packages sys
+--------------+---------------+----------------+---------------------+
|   ImageID    |    Repo/Tag   |    Package     |       Version       |
+--------------+---------------+----------------+---------------------+
| 2fa927b5cdd3 | ubuntu:latest |    systemd     |     229-4ubuntu6    |
| 2fa927b5cdd3 | ubuntu:latest |  systemd-sysv  |     229-4ubuntu6    |
| 2fa927b5cdd3 | ubuntu:latest |    sysv-rc     | 2.88dsf-59.3ubuntu2 |
...
...
```

This query will show all installations of the 'curl' package for each container image listed in the ~/myimages.txt file, along with the version of curl.

```
# anchore explore --imagefile ~/myimages.txt query has-package curl
+--------------+-----------------------+------------+---------+----------------------+
|   ImageID    |        Repo/Tag       | QueryParam | Package |       Version        |
+--------------+-----------------------+------------+---------+----------------------+
| 6a77ab6655b9 |        centos:6       |    curl    |   curl  |    7.19.7-52.el6     |
| 20c80ee30a09 | ryguyrg/neo4j-panama- |    curl    |   curl  |   7.38.0-4+deb8u3    |
|              |     papers:latest     |            |         |                      |
| 8fe6580be3ef |   slackbridge:latest  |    curl    |   curl  |  7.43.0-1ubuntu2.1   |
| db688f102aeb |     devbad:latest     |    curl    |   curl  | 7.29.0-25.el7.centos |
+--------------+-----------------------+------------+---------+----------------------+
```

This query will show the same, but for 'curl', 'systemd' and 'findutils' packages combined.

```
# anchore explore --imagefile ~/myimages.txt query has-package curl systemd findutils
+--------------+-----------------------+------------+-----------+----------------------+
|   ImageID    |        Repo/Tag       | QueryParam |  Package  |       Version        |
+--------------+-----------------------+------------+-----------+----------------------+
| 89fbcb00e7a2 |     devgood:latest    |  systemd   |  systemd  |     229-4ubuntu6     |
| 89fbcb00e7a2 |     devgood:latest    | findutils  | findutils | 4.6.0+git+20160126-2 |
| 6a77ab6655b9 |        centos:6       |    curl    |    curl   |    7.19.7-52.el6     |
| 6a77ab6655b9 |        centos:6       | findutils  | findutils |     4.4.2-9.el6      |
| 20c80ee30a09 | ryguyrg/neo4j-panama- |    curl    |    curl   |   7.38.0-4+deb8u3    |
|              |     papers:latest     |            |           |                      |
| 20c80ee30a09 | ryguyrg/neo4j-panama- |  systemd   |  systemd  |    215-17+deb8u4     |
|              |     papers:latest     |            |           |                      |
| 20c80ee30a09 | ryguyrg/neo4j-panama- | findutils  | findutils |      4.4.2-9+b1      |
|              |     papers:latest     |            |           |                      |
| 8fe6580be3ef |   slackbridge:latest  |    curl    |    curl   |  7.43.0-1ubuntu2.1   |
| 8fe6580be3ef |   slackbridge:latest  |  systemd   |  systemd  |    225-1ubuntu9.1    |
| 8fe6580be3ef |   slackbridge:latest  | findutils  | findutils |    4.4.2-9build1     |
| db688f102aeb |     devbad:latest     |    curl    |    curl   | 7.29.0-25.el7.centos |
| db688f102aeb |     devbad:latest     |  systemd   |  systemd  |    219-19.el7_2.9    |
| db688f102aeb |     devbad:latest     | findutils  | findutils |     4.5.11-5.el7     |
+--------------+-----------------------+------------+-----------+----------------------+
```

This query shows, for each image listed in the ~/myimages.txt file, any package differences (in the input image and not in its base, in the base but not in the input image, or in both images but at different version levels).

```
# anchore explore --imagefile ~/myimages.txt query show-pkg-diffs base
+--------------+----------------+----------------+-------------------+-------------------+---------------------+
|   ImageId    |    Repo/Tag    | CompareImageId |      Package      | InputImageVersion | CompareImageVersion |
+--------------+----------------+----------------+-------------------+-------------------+---------------------+
| 89fbcb00e7a2 | devgood:latest |      base      |        wget       |  1.17.1-1ubuntu1  |     NOTINSTALLED    |
| 89fbcb00e7a2 | devgood:latest |      base      |  ca-certificates  |  20160104ubuntu1  |     NOTINSTALLED    |
| 89fbcb00e7a2 | devgood:latest |      base      | libssl1.0.0:amd64 | 1.0.2g-1ubuntu4.1 |     NOTINSTALLED    |
| 89fbcb00e7a2 | devgood:latest |      base      |   libidn11:amd64  |   1.32-3ubuntu1   |     NOTINSTALLED    |
| 89fbcb00e7a2 | devgood:latest |      base      |      openssl      | 1.0.2g-1ubuntu4.1 |     NOTINSTALLED    |
+--------------+----------------+----------------+-------------------+-------------------+---------------------+
```

This query shows, for each base image, popular packages that have been added by images that have been derived from said base. This query could be used for example to determine candidate package that could be added to the base image to reduce the number of unique container layers in your system, and simplify application dockerfiles.

```
# anchore explore query common-packages all
+--------------+-------------------+-------------------------+
|    BaseId    |      Package      | *ChildImagesWithPackage |
+--------------+-------------------+-------------------------+
| 2fa927b5cdd3 |        wget       |            3            |
| 2fa927b5cdd3 |      openssl      |            3            |
| 2fa927b5cdd3 | libssl1.0.0:amd64 |            3            |
| 2fa927b5cdd3 |   libidn11:amd64  |            3            |
| 2fa927b5cdd3 |  ca-certificates  |            3            |
| 904d6c400333 |        wget       |            1            |
| 904d6c400333 |     gpg-pubkey    |            1            |
| 4244d33b9b0e |        sudo       |            1            |
+--------------+-------------------+-------------------------+
```

## Control and Status Queries

This query shows that status of the 'base' image for each container image listed in the ~/myimages.txt file.  If the status is 'up-to-date', it means that the container image that the input image was initially built from (e.g. what was specified in the input image's FROM line in its Dockerfile) is the same currently as it was when it was originally built.  The status is 'out-of-date', it means that if you were to rebuild the input image with the same Dockerfile, it would result in a different final image since the base has since been updated (indicated by the LatestBaseId column).  This query can be used to determine how 'fresh' the analyzed container images are with respect to their base images, and could trigger an action to rebuild and redeploy the application containers if they are getting too far out of date from their bases.

```
# anchore  explore --imagefile ~/myimages.txt query base-status  all
+--------------+-----------------------+---------------+-----------------------+------------+--------------+--------------------+
| InputImageId |     InputRepo/Tag     | CurrentBaseId |  CurrentBaseRepo/Tag  |   Status   | LatestBaseId | LatestBaseRepo/Tag |
+--------------+-----------------------+---------------+-----------------------+------------+--------------+--------------------+
| db688f102aeb |     devbad:latest     |  db688f102aeb |     devbad:latest     | up-to-date |     N/A      |        N/A         |
| 20c80ee30a09 | ryguyrg/neo4j-panama- |  20c80ee30a09 | ryguyrg/neo4j-panama- | up-to-date |     N/A      |        N/A         |
|              |     papers:latest     |               |     papers:latest     |            |              |                    |
| 8fe6580be3ef |   slackbridge:latest  |  0b4516a442e7 |      ubuntu:wily      | up-to-date |     N/A      |        N/A         |
| 89fbcb00e7a2 |     devgood:latest    |  2fa927b5cdd3 |     ubuntu:latest     | up-to-date |     N/A      |        N/A         |
| 6a77ab6655b9 |        centos:6       |  6a77ab6655b9 |        centos:6       | up-to-date |     N/A      |        N/A         |
+--------------+-----------------------+---------------+-----------------------+------------+--------------+--------------------+
```

This query shows the final anchore gate action for each container image listed in the ~/myimages.txt file.  

```
# anchore  explore --imagefile ~/myimages.txt query has-gateaction all
+--------------+-----------------------+-------+---------+--------+
|   ImageID    |        Repo/Tag       |  Gate | Trigger | Action |
+--------------+-----------------------+-------+---------+--------+
| 89fbcb00e7a2 |     devgood:latest    | FINAL |  FINAL  |  WARN  |
| 6a77ab6655b9 |        centos:6       | FINAL |  FINAL  |   GO   |
| 20c80ee30a09 | ryguyrg/neo4j-panama- | FINAL |  FINAL  |   GO   |
|              |     papers:latest     |       |         |        |
| 8fe6580be3ef |   slackbridge:latest  | FINAL |  FINAL  |   GO   |
| db688f102aeb |     devbad:latest     | FINAL |  FINAL  |  STOP  |
+--------------+-----------------------+-------+---------+--------+
```

This query shows only those images from ~/myimages.txt that are currently showing a STOP action in one or more of their latest anchore gate policy evaluations.

```
# anchore  explore --imagefile ~/myimages.txt query has-gateaction STOP
+--------------+---------------+-------+---------+--------+
|   ImageID    |    Repo/Tag   |  Gate | Trigger | Action |
+--------------+---------------+-------+---------+--------+
| db688f102aeb | devbad:latest | FINAL |  FINAL  |  STOP  |
+--------------+---------------+-------+---------+--------+
```

# Security Queries

This query will scan the input image package manifests and display any known CVE vulnerabilities against installed packages, along with the fix package version.  In addition, the scan will show the 'earliest' image in which the vulnerable package is installed (FixImages column), and which images that have been directly or indirectly derived from said image the vulnerable package has been inherited (RebuildImages column).  This query can be used to first determine if any known vulnerable package installations are present, and then as a guide to help remedy the vulnerability in an efficient manner: update the vulnerable images by installing the fixed package, and then simply re-build and re-deploy the child images (no need to manually update those packages since they will inherit the fix upon rebuild, just as they inherited the vulnerability when originally built).

```
# anchore explore query cve-scan all
+---------------+------------+----------------+--------------------+--------------------+--------------------+--------------------+
|     CVEID     |  Severity  | *TotalAffected | VulnerablePackage  |    FixAvailable    |     FixImages      |   RebuildImages    |
+---------------+------------+----------------+--------------------+--------------------+--------------------+--------------------+
| CVE-2016-1234 |   Medium   |       9        | glibc-2.19-18+deb8 |        None        | 2fa927b5cdd3(ubunt | 89fbcb00e7a2(devgo |
|               |            |                |         u4         |                    | u:latest),0d409d33 | od:latest),efc0c83 |
|               |            |                |                    |                    | b27e(nginx:latest) | dd448(devgood1:lat |
|               |            |                |                    |                    | ,4244d33b9b0e(mong | est),bce886d12ce7( |
|               |            |                |                    |                    | o:latest),0b4516a4 | devbad1:latest),dd |
|               |            |                |                    |                    | 42e7(ubuntu:wily), | 8e3ac65a45(devbad0 |
|               |            |                |                    |                    | 43c923d57784(redis |      :latest)      |
|               |            |                |                    |                    |      :latest)      |                    |
| CVE-2015-8853 |   Medium   |       5        | perl-5.20.2-3+deb8 | perl-5.20.2-3+deb8 | 0d409d33b27e(nginx | bce886d12ce7(devba |
|               |            |                |         u4         |         u5         | :latest),4244d33b9 | d1:latest),dd8e3ac |
|               |            |                |                    |                    | b0e(mongo:latest), | 65a45(devbad0:late |
|               |            |                |                    |                    | 43c923d57784(redis |        st)         |
|               |            |                |                    |                    |      :latest)      |                    |

# anchore explore query cve-scan all
+---------------+----------+----------------+-------------------------+----------------------------+----------------------------+
|     CVEID     | Severity | *TotalAffected |       FixAvailable      |         FixImages          |       RebuildImages        |
+---------------+----------+----------------+-------------------------+----------------------------+----------------------------+
| CVE-2015-8853 |  Medium  |       2        |   perl-5.20.2-3+deb8u5  | 0d409d33b27e(nginx:latest) | 4f4fe87e72ea(devgood4:late |
|               |          |                |                         |                            |            st)             |
| CVE-2014-3127 |  Medium  |       1        |   dpkg-1.16.7ubuntu6.2  | 3e314f95dcac(ubuntu:quanta |            None            |
|               |          |                |                         |             l)             |                            |
| CVE-2014-0471 |  Medium  |       1        |   dpkg-1.16.7ubuntu6.1  | 3e314f95dcac(ubuntu:quanta |            None            |
|               |          |                |                         |             l)             |                            |
| CVE-2013-4576 |  Medium  |       1        | gnupg-1.4.11-3ubuntu4.4 | 3e314f95dcac(ubuntu:quanta |            None            |
|               |          |                |                         |             l)             |                            |
...
...
```