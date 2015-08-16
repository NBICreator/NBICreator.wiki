### Sources
The NetInstall workflow accepts the following sources:

| Source                   | Description                                                |
|:-------------------------|:-----------------------------------------------------------|
| Install OS X Version.app | OS X Installer application from the Mac App Store          |
| InstallESD.dmg           | Disk Image containing the OS X installer and source files* |

* This Disk Image can be extracted from an OS X Installer application, or from using this technique: Link to article about extracting internet recovery InstallESD

### Settings
For general NetInstall image settings, see: [General]

The NetInstall workflow currently doesn't have any extra settings.

### Requirements
The NetInstall workflow uses a shell script from Apple's System Image Utility to create a NetInstall image. System Image Utility is installed on every Mac and can be found in these locations, depending on OS version:

**10.7 - 10.9**

    /System/Library/CoreServices/System Image Utility.app
**10.10**

    /System/Library/CoreServices/Applications/System Image Utility.app

The script however is located in the SIUFoundation.framework  which can be found in these locations, depending on OS Version:


**10.7 - 10.10**

    .../System Image Utility.app/Contents/Frameworks/SIUFoundation.framework/Versions/A/XPCServices/com.apple.SIUAgent.xpc/Contents/Resources/createNetInstall.sh

**10.11**

    /System/Library/PrivateFrameworks/SIUFoundation.framework/Versions/A/XPCServices/com.apple.SIUAgent.xpc/Contents/Resources/createNetInstall.sh