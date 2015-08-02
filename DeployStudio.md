DeployStudio

### Sources
The DeployStudio workflow accepts the following sources:

| Source                                 | Description                   |
|:---------------------------------------|:------------------------------|
| OS X System **AND** Recovery partition | Read below for further detail |

Deploy Studio creates it's NetBoot set from an OS X installation, not an installer. It also uses some items from the installations recovery partition which makes a matching recovery partition a requirement. (Matching means both OS Version and build).

You can use any source media containing an OS X installation that also have a matching recovery partiton.

The recommended source is an unbooted OS X Disk Image created with [AutoDMG](https://github.com/MagerValp/AutoDMG) from an OS X installer application. It contains both the system and recovery partition.

### Settings
For general NetBoot Image settings, see: [General]

The NetInstall workflow currently doesn't have any extra settings.