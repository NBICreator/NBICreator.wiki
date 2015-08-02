### Sources
The NetInstall workflow accepts the following sources:

| Source                          | Description                                                                 |
|:--------------------------------|:----------------------------------------------------------------------------|
| Install OS X "Version Name".app | OS X Installer application downloaded from the Mac App Store                |
| InstallESD.dmg                  | Image file contained in OS X Installer or downloaded from internet recovery |

### Settings
For general NetBoot Image settings, see: [General]

The NetInstall workflow currently doesn't have any extra settings.

### Requirements
The NetInstall workflow uses a shell script from Apples System Image Utility to create a NetInstall NetBoot set. System Image Utility is installed on every Mac an can be found in these locations, depending on OS version:

10.7 - 10.9
/System/Library/CoreServices/
10.10
/System/Library/CoreServices/Applications

The script however is located in the ".framework bundle which can be found in these locations, depending on OS Version:"

10.7 - 10.10
/System/Library/CoreServices
10.11
/System/Library/CoreServices

