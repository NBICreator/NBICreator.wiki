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

* This Disk Image can be extracted from an OS X Installer application, or from using this technique: Link to article about extracting InstallESD from internet recovery

### Settings
The following settings are available for Imagr NetInstall images:
* [[General]]
* [[Options]]
* [[Extra]]
* [[Casper Imaging]]