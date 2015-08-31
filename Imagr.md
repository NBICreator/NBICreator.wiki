### Description
Imagr is an application that runs in a NetInstall image to help restore disk images, install packages and run customized workflows downloaded from a repository.

To read more, visit the project page on GitHub: [Imagr](https://github.com/grahamgilbert/imagr)

**Note**: The Imagr NetInstall image will not work by itself, it requires a web server to serve it's content. NBICreator will only help to create a complete NetInstall image with the Imagr application and all required dependencies included. The web server will have to be set up separately.

### Sources
The Imagr workflow accepts the following sources:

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
* [[Imagr Settings]]