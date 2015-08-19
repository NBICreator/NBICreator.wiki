### Sources
The DeployStudio workflow accepts the following sources:

| Source                                 | Description                   |
|:---------------------------------------|:------------------------------|
| OS X System **AND** Recovery partition | Read below for further detail |

Deploy Studio creates it's NetBoot set from an existing OS X system, not an installer. It also uses some items from the system's recovery partition which makes a matching recovery partition a requirement. (Matching means both OS and build version).

You can use any source media containing a OS X system that also contains a matching recovery partiton.

The recommended source is an unbooted OS X Disk Image created with [AutoDMG](https://github.com/MagerValp/AutoDMG) from an OS X installer application. It contains both the system and recovery partition.

### Settings
The following settings are available for DeployStudio NetInstall images:
* [[General]]
* [[Runtime]]
* [[Authentication]]
* [[Options (Deploy Studio)]]