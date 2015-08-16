### Description
Imagr is an application that runs in a NetInstall image to help restore disk images and install packages on a volume.

To read more, visit the project page on GitHub: [Imagr](https://github.com/grahamgilbert/imagr)

**Note**: Imagr will not work by itself, it will need a web server to serve it's content. NBICreator will only help to create a complete NetInstall image with the Imagr application and all required dependencies included. The web server will have to be set up separately.

### Sources
The Imagr workflow accepts the following sources:

| Source                   | Description                                                   |
|:-------------------------|:--------------------------------------------------------------|
| Install OS X Version.app | OS X Installer application from the Mac App Store             |
| InstallESD.dmg           | Disk Image containing the OS X installer and source files*    |
| NetInstall Image.nbi     | Existing NetInstall Image that want to add/update Imagr.app   |

* This Disk Image can be extracted from an OS X Installer application, or from using this technique: Link to article about extracting InstallESD from internet recovery

### Settings
The following settings are available for Imagr NetBoot sets:
* [[General]]
* [[Options]]
* **Imagr Settings**

Imagr require two settings to create a functional Imagr NetBoot set:

**Imagr Version**

Select the version of Imagr.app to be included in the NetInstall image. 

| Imagr Version    | Description                                                |
|:-----------------|:-----------------------------------------------------------|
| Latest Release   | Latest release will be downloaded from Imagr GitHub page   |
| Local Version    | A local copy of an Imagr application will be used          |
| `Version Number` | Selected version will be downloaded from Imagr GitHub page |

**Configuration URL**

This is the complete URL to the configuration plist hosted by your web server. This field sets the `serverurl` key in the Imagr.app Application preferences.

Example:

    http://192.168.0.1/imagr_configuration.plist

Read more about this on the Imagr wiki: [App Config](https://github.com/grahamgilbert/imagr/wiki/App-Config)

**Reporting URL**

This is the complete URL to the Imagr-server to receive the reporting notifications. This field sets the `reporturl` key in the Imagr.app Application preferences.

Example:

    http://192.168.0.1/reporting

Read more about this on the Imagr wiki: [App Config](https://github.com/grahamgilbert/imagr/wiki/Reporting)