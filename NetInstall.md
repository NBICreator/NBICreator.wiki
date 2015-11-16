### Description
NetInstall is Apple's name for a disk image served from a NetBoot server used for NetBooting a computer and installing the OS using the OS X installer application, the same application you download from the AppStore.

To read more, visit Apple's page on System Imaging: [System Imaging](https://www.apple.com/support/osxserver/systemimaging/)

### Sources
The NetInstall workflow accepts the following sources:

| Source                   | Description                                                |
|:-------------------------|:-----------------------------------------------------------|
| Install OS X Version.app | OS X Installer application from the Mac App Store          |
| InstallESD.dmg           | Disk Image containing the OS X installer and source files *|
| System & Recovery Disk   | OS X System volume with matching recovery partition **     |

\* InstallESD can be extracted from an OS X Installer Application, Recovery Partition or: [Der Flounder: Downloading Lion OS installers for your specific Mac model](https://derflounder.wordpress.com/2012/06/26/downloading-lion-os-installers-for-your-specific-mac-model/)

** System & Recovery Disk is only available for the 'Package Only' workflow type introduced in OS X 10.11

### Settings
The following settings are available for NetInstall images:
* [General](https://github.com/NBICreator/NBICreator/wiki/Settings-Tab:-General)
* [Advanced] (https://github.com/NBICreator/NBICreator/wiki/Settings-Tab:-Advanced) (Only Trusted NetBoot Servers)
* [Post-Install](https://github.com/NBICreator/NBICreator/wiki/Settings-Tab:-Post-Install)

### Requirements
The NetInstall workflow uses a shell script from Apple's System Image Utility to create a NetInstall image. System Image Utility is installed on every Mac and can be found in these locations, depending on OS version:

**10.7 - 10.9**

    /System/Library/CoreServices/System Image Utility.app
**10.10 - 10.11**

    /System/Library/CoreServices/Applications/System Image Utility.app

The script however is located in the SIUFoundation.framework  which can be found in these locations, depending on OS version:


**10.7 - 10.10**

    .../System Image Utility.app/Contents/Frameworks/SIUFoundation.framework/Versions/A/XPCServices/com.apple.SIUAgent.xpc/Contents/Resources/createNetInstall.sh

**10.11**

    /System/Library/PrivateFrameworks/SIUFoundation.framework/Versions/A/XPCServices/com.apple.SIUAgent.xpc/Contents/Resources/createNetInstall.sh