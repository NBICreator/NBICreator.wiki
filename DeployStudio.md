### Description
DeployStudio is an application that runs in a NetInstall image to help restore disk images, install packages and run customized workflows downloaded from a repository.

To read more, visit the DeployStudio website: [www.deploystudio.com](http://www.deploystudio.com)

**Note**: The DeployStudio NetInstall image will not work by itself, it will need a repository and a DeployStudio server to serve it's content. NBICreator will only help to create a complete NetInstall image with the DeployStudio application and all required dependencies included. The repository and server will have to be set up separately.

### Sources
The DeployStudio workflow accepts the following sources:

| Source                                 | Description                   |
|:---------------------------------------|:------------------------------|
| OS X System **AND** Recovery partition | Read below for further detail |

DeployStudio creates it's NetInstall image from an existing OS X system, not an installer. It also uses some items from the system's recovery partition which makes a matching recovery partition a requirement. (Matching means both OS and build version).

You can use any source media containing a OS X system that also contains a matching recovery partiton.

The recommended source is an unbooted OS X disk image created with [AutoDMG](https://github.com/MagerValp/AutoDMG) from an OS X installer application. It contains both the system and recovery partition.

### Settings
The following settings are available for DeployStudio NetInstall images:
* [General](https://github.com/NBICreator/NBICreator/wiki/Settings-Tab:-General)
* [Runtime (DeployStudio)] (https://github.com/NBICreator/NBICreator/wiki/Settings-Tab:-Runtime)
* [Authentication (DeployStudio)] (https://github.com/NBICreator/NBICreator/wiki/Settings-Tab:-Runtime)
* [Options (DeployStudio)] (https://github.com/NBICreator/NBICreator/wiki/Settings-Tab:-Options-DeployStudio)