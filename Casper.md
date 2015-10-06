### Description
Casper Imaging is an application that runs in a NetInstall image to help restore disk images, install packages and run customized workflows downloaded from a JAMF Software Server (JSS).

To read more, visit JAMF Softwares homepage: [Deployment and provisioning](http://www.jamfsoftware.com/products/casper-suite/deployment-and-provisioning/)

### Sources
The Casper Imaging workflow accepts the following sources:

| Source                   | Description                                                   |
|:-------------------------|:--------------------------------------------------------------|
| Install OS X Version.app | OS X Installer application from the Mac App Store             |
| InstallESD.dmg           | Disk Image containing the OS X installer and source files*    |
| NetInstall Image.nbi     | Existing NetInstall Image                                     |

* InstallESD can be extracted from an OS X Installer Application, Recovery Partition or: [Der Flounder: Downloading Lion OS installers for your specific Mac model](https://derflounder.wordpress.com/2012/06/26/downloading-lion-os-installers-for-your-specific-mac-model/)

### Settings
The following settings are available for Casper NetInstall images:
* [General](https://github.com/NBICreator/NBICreator/wiki/Settings-Tab:-General)
* [Options](https://github.com/NBICreator/NBICreator/wiki/Settings-Tab:-Options)
* [Extra] (https://github.com/NBICreator/NBICreator/wiki/Settings-Tab:-Extra)
* [Advanced] (https://github.com/NBICreator/NBICreator/wiki/Settings-Tab:-Advanced)
* [Debug] (https://github.com/NBICreator/NBICreator/wiki/Settings-Tab:-Debug)
* [Casper] (https://github.com/NBICreator/NBICreator/wiki/Settings-Tab:-Casper)