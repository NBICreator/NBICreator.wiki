## Required Settings
There are no required settings in the tab Post-Install.

## Settings

### Configuration Profiles
Add any configuration profiles you want to install on the NetBooted system.

### Packages and Scripts
Add any installer package and shell script you want to install and run on the NetBooted system.

#### Packages
* The installer package **MUST** be in the _flat_ package format, and component packages **MUST** be incorporated into a product archive.

* The installer package **MUST** support installing with the target set to a disk image volume. Not all packages are built to support that type of installation. 

Refer to this guide on the [AutoDMG] (https://github.com/MagerValp/AutoDMG) wiki to determine if the package you want to include will work: [Packages Suitable for Deployment] (https://github.com/MagerValp/AutoDMG/wiki/Packages-Suitable-for-Deployment)