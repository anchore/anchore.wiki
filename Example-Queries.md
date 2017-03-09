Anchore ships with a number of query modules that can be used to inspect analyzed container images, ranging from file level through to characteristics like known CVE vulnerabilities against installed packages.  In this document, we show examples of these queries.  Note that we're showing the default output format (table), but you can request JSON or plaintext output by passing in the 'anchore --json ...' and 'anchore --plain ...' options, respectively.

As the list of query modules grows, you can always get the latest list of available queries by running the 'anchore query' command.

```
# anchore query
+------------------------------+---------------------------------------------------------+
| Query                        | Help String                                             |
+------------------------------+---------------------------------------------------------+
| get-retrieved-files          | params: <source_filename> <destination_dir> ... help:   |
|                              | Extract <source_filename> from stored files and copy to |
|                              | local host at <destination_dir>/<source_filename>.  Use |
|                              | 'all' as <source_filename> to extract all stored files  |
|                              | into <destination_dir>                                  |
| has-final-gateaction         | params: <STOP|WARN|GO> <STOP|WARN|GO> ... help: use     |
|                              | 'all' to show all trigger/actions                       |
| has-gateaction               | params: <STOP|WARN|GO> <STOP|WARN|GO> ... help: use     |
|                              | 'all' to show all trigger/actions                       |
| has-package                  | params: <package> <package> ... help: search input      |
|                              | image(s) for specified <package> installations          |
| list-files-detail            | params: <directory prefix> <directory prefix> ... help: |
|                              | use 'all' to show all files                             |
| list-files                   | params: <directory> <directory> ... help: use 'all' to  |
|                              | show all files                                          |
| list-gem-detail              | params: <package name> <package name> ... help: use     |
|                              | 'all' to show all packages                              |
| list-gems                    | params: <package name> <package name> ... help: use     |
|                              | 'all' to show all packages                              |
| list-npm-detail              | params: <package name> <package name> ... help: use     |
|                              | 'all' to show all packages                              |
| list-npms                    | params: <package name> <package name> ... help: use     |
|                              | 'all' to show all packages                              |
| list-packages                | params: <package name> <package name> ... help: use     |
|                              | 'all' to show all packages                              |
| list-retrieved-files         | params: all | <file> <file> ... help: produce a list of |
|                              | all files that have been successfully retrieved and     |
|                              | stored during analysis of this image.  Files listed     |
|                              | here can be used as input to the get-retrieved-files    |
|                              | query.                                                  |
| show-distro                  | params: <distro> <distro> ... help: Shows the           |
|                              | distro/version that the container image is based on -   |
|                              | use 'all' for all or specify a string to filter the     |
|                              | results.                                                |
| show-layer-info              | params: all | onlyimage ... help: shows dockerfile      |
|                              | lines, associated layer IDs, and layer sizes.  If       |
|                              | 'onlyimage' is given, layers inherited from parent      |
|                              | images are not displayed.                               |
| list-content-search-matches  | params: <filename> <filename> ... help: use 'all' to    |
|                              | show all content search match filenames                 |
| list-image-attrs             | params: all ... help: list summary information about    |
|                              | image(s)                                                |
| list-package-detail          | params: <package name> <package name> ... help: use     |
|                              | 'all' to show all packages                              |
| list-package-licenses        | params: <license string> <license string> ... help: use |
|                              | 'all' to show all package/licenses                      |
| show-dockerfile              | params: all help: shows dockerfile lines.               |
| show-familytree              | params: all help: shows dockerfile lines.               |
| show-file-diffs              | params: <image ID to compare to> <another image ID>     |
|                              | exclude=</some/path> exclude=</some/other/path> ...     |
|                              | help: use 'base' as an imageId for comparison against   |
|                              | base image, and exclude=</some/path> to exclude results |
|                              | that begin with the supplied path string                |
| show-layers                  | params: all help: shows image layer IDs                 |
| show-non-packaged-files-diff | params: <all|directory depth> <path prefix>             |
|                              | <base|compare image ID> exclude=</some/path>            |
|                              | exclude=</some/other/path> ... help: <directory depth>  |
|                              | parameter is the depth of the directory search -        |
|                              | (default is 'all').  <path prefix> will filter any      |
|                              | result that does not begin with the supplied prefix     |
|                              | (default is '/').  <base|compare image ID> is either    |
|                              | 'base' or a specific image ID that will be used to      |
|                              | compare against (default is 'base').                    |
|                              | exclude=</some/path> will filter out any result that    |
|                              | begins with </some/path> and can be supplied multiple   |
|                              | times.                                                  |
| show-non-packaged-files      | params: <all|directory depth> <path prefix>             |
|                              | exclude=</some/path> exclude=</some/other/path> ...     |
|                              | help: <directory depth> parameter is the depth of the   |
|                              | directory search - (default is 'all').  <path prefix>   |
|                              | will filter any result that does not begin with the     |
|                              | supplied prefix (default is '/').  exclude=</some/path> |
|                              | will filter out any result that begins with             |
|                              | </some/path> and can be supplied multiple times.        |
| show-pkg-diffs               | params: <image ID to compare to> <another image ID> ... |
|                              | help: use 'base' to compare against base image          |
| base-status                  | params: <base image ID> <base image ID> ... help: use   |
|                              | 'all' to show all base image IDs                        |
| size-bins                    | params: <default>| binmax0 binmax1 binmax2 ... binmaxN  |
|                              | help: use 'default' for default bins, otherwith specify |
|                              | a list of integers starting with 0 to define custom     |
|                              | bins.  ex: 0 10 100 200                                 |
| common-packages              | params: <base image ID> <base image ID> ... help: use   |
|                              | 'all' to show all base image IDs                        |
| cve-scan-simple              | params: <Low|Medium|High|Critical|Unknown|Negligible>   |
|                              | <another level> ... help: use 'all' to scan for all     |
|                              | severity levels                                         |
| cve-scan                     | params: <Low|Medium|High|Critical|Unknown|Negligible>   |
|                              | <another level> ... help: use 'all' to scan for all     |
|                              | severity levels                                         |
| distro-bins                  | params: <all|summary> ... help: use 'all' to show       |
|                              | distros by version, use 'summarize' to show distro      |
|                              | count with any version                                  |
+------------------------------+---------------------------------------------------------+

```

## File Queries

This query lists all files that are in the ubuntu container image, along with the file permissions.

```
# anchore query --image ubuntu list-files all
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
# anchore query --image ubuntu list-files /bin /etc 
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

This query shows the same files/filtered files list, but provides more detail about each file including the file size, type, link destination (if the file is a link), and sha256 checksum.

```
# anchore query --image ubuntu list-files-detail all  | more
+--------------+---------------+---------------------------------------+-------+---------+-------+---------------------------------------+---------------------------------------+
| Image Id     | Repo Tags     | Filename                              | Type  | Size    | Mode  | Link Dest                             | Checksum                              |
+--------------+---------------+---------------------------------------+-------+---------+-------+---------------------------------------+---------------------------------------+
| bd3d4369aebc | ubuntu:latest | /var/lib/dpkg/info/libapt-            | file  | 147079  | 0644  | NA                                    | 7b52c2d5d0782ad13170cd906e99ffdc102af |
|              |               | pkg5.0:amd64.symbols                  |       |         |       |                                       | 47ba9cd0222a1825e53311006b5           |
| bd3d4369aebc | ubuntu:latest | /usr/share/locale/de/LC_MESSAGES      | file  | 26167   | 0644  | NA                                    | f34e7f897a5e8a92fbca8c178b37014b9cff1 |
|              |               | /libapt-pkg5.0.mo                     |       |         |       |                                       | 57310c78395051d1a5bd3593e8d           |
| bd3d4369aebc | ubuntu:latest | /usr/share/zoneinfo/posix/Africa/Cona | slink | 24      | 0777  | ../../Atlantic/St_Helena              | DIRECTORY_OR_OTHER                    |
|              |               | kry                                   |       |         |       |                                       |                                       |
| bd3d4369aebc | ubuntu:latest | /usr/share/zoneinfo/Asia/Oral         | file  | 1017    | 0644  | NA                                    | 76aa8dc5b8dd07ddc6d5fa1322eb424d92965 |
|              |               |                                       |       |         |       |                                       | 370dc85bc6d3443d3dca397ea88           |
| bd3d4369aebc | ubuntu:latest | /usr/share/zoneinfo/America/La_Paz    | file  | 243     | 0644  | NA                                    | 2f6f5e9abf9c5cbce3a785f3d601b28cb06e2 |
|              |               |                                       |       |         |       |                                       | 461131fb0311225f1d74fc59f91           |
| bd3d4369aebc | ubuntu:latest | /usr/share/zoneinfo/Asia/Srednekolyms | file  | 1237    | 0644  | NA                                    | b7892d01de405841ec637d3c50758d7ef8455 |
|              |               | k                                     |       |         |       |                                       | 66356d145d410df4fd32d413d2b           |
| bd3d4369aebc | ubuntu:latest | /var/lib/dpkg/info/libstdc++6:amd64.t | file  | 60      | 0644  | NA                                    | f2bec0f57ef529571abb4370d4e3cfa911ae3 |
|              |               | riggers                               |       |         |       |                                       | 606a0d31559bca5980c0a1de91e           |
| bd3d4369aebc | ubuntu:latest | /sbin/installkernel                   | file  | 2638    | 0755  | NA                                    | ab0bedb106c10aa2c2ce88ca6bb9db1a97385 |
|              |               |                                       |       |         |       |                                       | 4049b36a9961a532c4496051815           |
| bd3d4369aebc | ubuntu:latest | /usr/share/bash-                      | file  | 921     | 0644  | NA                                    | c3dcadb79aa4b54a8c09721acae529ad6d264 |
|              |               | completion/completions/rtcwake        |       |         |       |                                       | c794c64068d9f0e279039267f9c           |
...
```

This query shows all file differences between the 'devgood' container image and its base image (ubuntu in this case).  The output will show if the MD5 checksums of the files are different, or will display 'NOTINSTALLED' if the file exists in one image or the other, but not both.

```
# anchore query --image devgood show-file-diffs base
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

This query lists all distro (RPM, DPKG, APKG, etc.) packages installed in the ubuntu container image, along with the package version.

```
# anchore query --image ubuntu list-packages all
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

This query lists all distro packages installed in the ubuntu image that begin with the string 'sys'.

```
# anchore query --image ubuntu list-packages sys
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
# anchore query --imagefile ~/myimages.txt has-package curl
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
# anchore query --imagefile ~/myimages.txt has-package curl systemd findutils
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
# anchore query --imagefile ~/myimages.txt show-pkg-diffs base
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
# anchore query common-packages all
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

This query will show all Ruby Gem packages that were found installed in the analyzed container:

```
# anchore query --image ruby list-gems all
+--------------+-----------------------+-----------------+---------+-------------------------+
| Image Id     | Repo Tags             | *Package Name   | Version | Location                |
+--------------+-----------------------+-----------------+---------+-------------------------+
| 936395c9ae10 | docker.io/ruby:latest | test-unit       | 3.1.5   | /usr/local/lib/ruby/gem |
|              |                       |                 |         | s/2.3.0/specifications  |
|              |                       |                 |         | /test-                  |
|              |                       |                 |         | unit-3.1.5.gemspec      |
| 936395c9ae10 | docker.io/ruby:latest | rubygems-update | 2.6.8   | /usr/local/lib/ruby/gem |
|              |                       |                 |         | s/2.3.0/specifications  |
|              |                       |                 |         | /rubygems-              |
|              |                       |                 |         | update-2.6.8.gemspec    |
| 936395c9ae10 | docker.io/ruby:latest | rdoc            | 4.2.1   | /usr/local/lib/ruby/gem |
|              |                       |                 |         | s/2.3.0/specifications/ |
|              |                       |                 |         | default/rdoc-4.2.1.gems |
|              |                       |                 |         | pec                     |
| 936395c9ae10 | docker.io/ruby:latest | rake            | 10.4.2  | /usr/local/lib/ruby/gem |
|              |                       |                 |         | s/2.3.0/specifications/ |
|              |                       |                 |         | rake-10.4.2.gemspec     |
...
...
```
This query will list Gems, but with more detail about each installed package:

```
# anchore query --image ruby list-gem-detail all
+--------------+----------------+--------------+---------+----------------+----------------+---------------+----------------+
| Image Id     | Repo Tags      | Package Name | Version | Origin         | Source         | License       | Location       |
+--------------+----------------+--------------+---------+----------------+----------------+---------------+----------------+
| 936395c9ae10 | docker.io/ruby | bundler      | 1.13.6  | André Arko     | http://bundler | MIT           | /usr/local/lib |
|              | :latest        |              |         | Samuel Giddins | .io            |               | /ruby/gems/2.3 |
|              |                |              |         |                |                |               | .0/specificati |
|              |                |              |         |                |                |               | ons/bundler-1. |
|              |                |              |         |                |                |               | 13.6.gemspec   |
| 936395c9ae10 | docker.io/ruby | rubygems-    | 2.6.8   | Jim Weirich    | https://rubyge | Ruby MIT      | /usr/local/lib |
|              | :latest        | update       |         | Chad Fowler    | ms.org         |               | /ruby/gems/2.3 |
|              |                |              |         | Eric Hodel     |                |               | .0/specificati |
|              |                |              |         |                |                |               | ons/rubygems-u |
|              |                |              |         |                |                |               | pdate-2.6.8.ge |
|              |                |              |         |                |                |               | mspec          |
...
...
```

This query will show all Node Package Manager (NPM) packages that were found installed in the analyzed container:

```
# anchore query --image node list-npms all
+--------------+-----------------------+------------------------------+---------+------------------------------------------+
| Image Id     | Repo Tags             | *Package Name                | Version | Location                                 |
+--------------+-----------------------+------------------------------+---------+------------------------------------------+
| f5eca816b45d | docker.io/node:latest | xtend                        | 4.0.1   | /usr/local/lib/node_modules/npm/node_mod |
|              |                       |                              |         | ules/request/node_modules/har-           |
|              |                       |                              |         | validator/node_modules/is-my-json-       |
|              |                       |                              |         | valid/node_modules/xtend/package.json    |
| f5eca816b45d | docker.io/node:latest | write-file-atomic            | 1.2.0   | /usr/local/lib/node_modules/npm/node_mod |
|              |                       |                              |         | ules/write-file-atomic/package.json      |
...
...
```

This query will list NPMs, but with more detail about each installed package:

```
# anchore query --image node list-npm-detail all | more
+--------------+-----------------------+------------------------------+---------+------------------------------------------+------------------------------------------+----------------------------+------------------------------------------+
| Image Id     | Repo Tags             | Package Name                 | Version | Origin                                   | Source                                   | License                    | Location                                 |
+--------------+-----------------------+------------------------------+---------+------------------------------------------+------------------------------------------+----------------------------+------------------------------------------+
| f5eca816b45d | docker.io/node:latest | lodash.union                 | 4.6.0   | John-David Dalton                        | git+https://github.com/lodash/lodash.git | MIT                        | /usr/local/lib/node_modules/npm/node_mod |
|              |                       |                              |         | (http://allyoucanleet.com/)              |                                          |                            | ules/lodash.union/package.json           |
| f5eca816b45d | docker.io/node:latest | spdx-license-ids             | 1.2.0   | Shinnosuke Watanabe                      | git+https://github.com/shinnn/spdx-      | Unlicense                  | /usr/local/lib/node_modules/npm/node_mod |
|              |                       |                              |         | (https://github.com/shinnn)              | license-ids.git                          |                            | ules/validate-npm-package-               |
|              |                       |                              |         |                                          |                                          |                            | license/node_modules/spdx-expression-    |
|              |                       |                              |         |                                          |                                          |                            | parse/node_modules/spdx-license-         |
|              |                       |                              |         |                                          |                                          |                            | ids/package.json                         |
```


## Image Queries

This query shows the container image layer information, including the size of the layer as well as the line/command that corresponds to the layer:

```
# anchore query --image myimage show-layer-info all
+--------------+----------------+------------------------------------------------------------------+------------------+--------------------------------------------------------------------------------+-----------------------+
| Image Id     | Repo Tags      | Layer Id                                                         | Layer Size Bytes | Dockerfile Line                                                                | Inherited From Parent |
+--------------+----------------+------------------------------------------------------------------+------------------+--------------------------------------------------------------------------------+-----------------------+
| 176b250d5845 | myimage:latest | 176b250d5845697daf1b6604e349df80f206952f17c56b08108cc5d9bf838181 | 0                | CMD ["/bin/echo" "HELLO WORLD FROM GOOD DEV"]                                  | False                 |
| 176b250d5845 | myimage:latest | e2e34af2c7ccf396cd5353f63603c0716c0b633d9d0aa0403a43ea08b1664426 | 96802401         | RUN yum -y install wget                                                        | False                 |
| 176b250d5845 | myimage:latest | 904d6c400333c03490f618654231344a9129cd4946049dc2878ce53558e7b816 | 0                | CMD ["/bin/bash"]                                                              | True                  |
| 176b250d5845 | myimage:latest | unknown                                                          | 0                | LABEL name=CentOS Base Image vendor=CentOS license=GPLv2 build-date=2016-06-02 | True                  |
| 176b250d5845 | myimage:latest | unknown                                                          | 196743438        | ADD file:110f48bbb65584f70f0a2a8d77e835ee9165e701cc43b0f9365cddf97068548a in / | True                  |
| 176b250d5845 | myimage:latest | unknown                                                          | 0                | MAINTAINER The CentOS Project <cloud-ops@centos.org>                           | True                  |
+--------------+----------------+------------------------------------------------------------------+------------------+--------------------------------------------------------------------------------+-----------------------+
```

The following queries are interesting when given a set of images.  The first shows, for a set of images in "imagefile", counts of which Linux distros the images are based upon.

```
# anchore query --imagefile ~/myimages.txt distro-bins default
+--------+----------------+--------------+------------------------------------------------------------------+
| Distro | Distro Version | *Image Count | Image Ids                                                        |
+--------+----------------+--------------+------------------------------------------------------------------+
| centos | 7              | 3            | 48af7837cb77b2feef400dd91ff5c9d770e8e29905bf122060c8e7cdc842c0d6 |
|        |                |              | 176b250d5845697daf1b6604e349df80f206952f17c56b08108cc5d9bf838181 |
|        |                |              | 7a3866e0e06ea1e2582419bf7992b4857e659f203cf329a7ccd83c8645a73deb |
| ubuntu | 16.04          | 2            | bd3d4369aebc4945be269859df0e15b1d32fefa2645f5699037d7d8c6b415a10 |
|        |                |              | 2fa927b5cdd31cdec0027ff4f45ef4343795c7a2d19a9af4f32425132a222330 |
| ubuntu | 14.04          | 1            | 38c759202e30c0d088367425a0252634c3b401e77d547d16ea25d2af6836224d |
| debian | 8              | 1            | d47ce68cdcfde4c4db174683afcc2e9121642a4fb89c8955964c764abdd84bc4 |
| debian | 7              | 1            | dd8e3ac65a4551db532ccc4f757307de0a9fd099195fe3be1dcc7def5f6dd9b6 |
| alpine | 3.4.0          | 1            | 254fe143717cdc6ee11e9ee64fee796e44b5f02bdb7b1fa7026df3ac84a67c01 |
+--------+----------------+--------------+------------------------------------------------------------------+
```

This query shows counts of images sizes for a given list of images.

```
# anchore query --imagefile ~/myimages.txt size-bins default
+-----------------+-------------+------------------------------------------------------------------+
| Size Range(MBs) | Image Count | Image Ids                                                        |
+-----------------+-------------+------------------------------------------------------------------+
| 0-25            | 1           | 254fe143717cdc6ee11e9ee64fee796e44b5f02bdb7b1fa7026df3ac84a67c01 |
| 25-50           | 0           | N/A                                                              |
| 50-100          | 0           | N/A                                                              |
| 100-250         | 5           | 48af7837cb77b2feef400dd91ff5c9d770e8e29905bf122060c8e7cdc842c0d6 |
|                 |             | bd3d4369aebc4945be269859df0e15b1d32fefa2645f5699037d7d8c6b415a10 |
|                 |             | d47ce68cdcfde4c4db174683afcc2e9121642a4fb89c8955964c764abdd84bc4 |
|                 |             | 38c759202e30c0d088367425a0252634c3b401e77d547d16ea25d2af6836224d |
|                 |             | 2fa927b5cdd31cdec0027ff4f45ef4343795c7a2d19a9af4f32425132a222330 |
| 250-500         | 3           | 176b250d5845697daf1b6604e349df80f206952f17c56b08108cc5d9bf838181 |
|                 |             | 7a3866e0e06ea1e2582419bf7992b4857e659f203cf329a7ccd83c8645a73deb |
|                 |             | dd8e3ac65a4551db532ccc4f757307de0a9fd099195fe3be1dcc7def5f6dd9b6 |
| 500-1000        | 0           | N/A                                                              |
| 1000++          | 0           | N/A                                                              |
+-----------------+-------------+------------------------------------------------------------------+
```


## Control and Status Queries

This query shows that status of the 'base' image for each container image listed in the ~/myimages.txt file.  If the status is 'up-to-date', it means that the container image that the input image was initially built from (e.g. what was specified in the input image's FROM line in its Dockerfile) is the same currently as it was when it was originally built.  The status is 'out-of-date', it means that if you were to rebuild the input image with the same Dockerfile, it would result in a different final image since the base has since been updated (indicated by the LatestBaseId column).  This query can be used to determine how 'fresh' the analyzed container images are with respect to their base images, and could trigger an action to rebuild and redeploy the application containers if they are getting too far out of date from their bases.

```
# anchore query --imagefile ~/myimages.txt base-status  all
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
# anchore query --imagefile ~/myimages.txt has-gateaction all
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
# anchore query --imagefile ~/myimages.txt has-gateaction STOP
+--------------+---------------+-------+---------+--------+
|   ImageID    |    Repo/Tag   |  Gate | Trigger | Action |
+--------------+---------------+-------+---------+--------+
| db688f102aeb | devbad:latest | FINAL |  FINAL  |  STOP  |
+--------------+---------------+-------+---------+--------+
```

## Security Queries

This query will scan the input image package manifests and display any known CVE vulnerabilities against installed packages, along with the fix package version.  In addition, the scan will show the 'earliest' image in which the vulnerable package is installed (FixImages column), and which images that have been directly or indirectly derived from said image the vulnerable package has been inherited (RebuildImages column).  This query can be used to first determine if any known vulnerable package installations are present, and then as a guide to help remedy the vulnerability in an efficient manner: update the vulnerable images by installing the fixed package, and then simply re-build and re-deploy the child images (no need to manually update those packages since they will inherit the fix upon rebuild, just as they inherited the vulnerability when originally built).

```
# anchore query cve-scan all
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
| CVE-2015-5276 |   Medium   |       3        |  gcc-4.9-4.9.2-10  |        None        | 0d409d33b27e(nginx |        None        |
|               |            |                |                    |                    | :latest),0b4516a44 |                    |
|               |            |                |                    |                    | 2e7(ubuntu:wily),4 |                    |
|               |            |                |                    |                    | 3c923d57784(redis: |                    |
|               |            |                |                    |                    |      latest)       |                    |
...
...
```

This query shows just CVE information, without performing on how the vulnerability information trickles up into other derived images.

```
# anchore query --image ubuntu cve-scan-simple all
+---------------+----------+----------------+------------------------------------------------------------------+-------------------------------------------------------------+
| *CVE ID       | Severity | Affected Count | Affected Image Ids                                               | URL                                                         |
+---------------+----------+----------------+------------------------------------------------------------------+-------------------------------------------------------------+
| CVE-2016-6349 | Medium   | 1              | bd3d4369aebc4945be269859df0e15b1d32fefa2645f5699037d7d8c6b415a10 | http://people.ubuntu.com/~ubuntu-security/cve/CVE-2016-6349 |
| CVE-2016-6323 | Low      | 1              | bd3d4369aebc4945be269859df0e15b1d32fefa2645f5699037d7d8c6b415a10 | http://people.ubuntu.com/~ubuntu-security/cve/CVE-2016-6323 |
| CVE-2016-6313 | High     | 1              | bd3d4369aebc4945be269859df0e15b1d32fefa2645f5699037d7d8c6b415a10 | http://people.ubuntu.com/~ubuntu-security/cve/CVE-2016-6313 |
| CVE-2016-5417 | Low      | 1              | bd3d4369aebc4945be269859df0e15b1d32fefa2645f5699037d7d8c6b415a10 | http://people.ubuntu.com/~ubuntu-security/cve/CVE-2016-5417 |
| CVE-2016-5011 | Low      | 1              | bd3d4369aebc4945be269859df0e15b1d32fefa2645f5699037d7d8c6b415a10 | http://people.ubuntu.com/~ubuntu-security/cve/CVE-2016-5011 |
| CVE-2016-3706 | Medium   | 1              | bd3d4369aebc4945be269859df0e15b1d32fefa2645f5699037d7d8c6b415a10 | http://people.ubuntu.com/~ubuntu-security/cve/CVE-2016-3706 |
...
...
```