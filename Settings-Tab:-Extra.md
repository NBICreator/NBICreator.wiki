## Required Settings
There are no required settings in the tab Extra.

## Settings

### Certificates
Add any certificate you want to import in the system keychain on your NetInstall image.

This feature is still experimental and not fully tested, just implemented for further testing, so anything you discover while using it, please open a issue here on GitHub so I can resolve it.

Import currently supports PEM and DER encoded certificates.

### Packages
Add any installer packages you want to install on your NetInstall image.

Depending on how the NBI file is structured, the system image may be included in a wrapper image. These packages will always install to the system image, not the wrapper.

The package **MUST** support installing with the target set to a disk image volume. Not all packages are built to support that type of installation. 

Refer to this guide on the [AutoDMG] (https://github.com/MagerValp/AutoDMG) wiki to determine if the package you want to include will work: [Packages Suitable for Deployment] (https://github.com/MagerValp/AutoDMG/wiki/Packages-Suitable-for-Deployment)