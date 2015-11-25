## Required Settings
There are no required settings in the tab Options (DeployStudio).

## Settings

### Python

When this is enabled, the required libraries and binaries will be copied from the source to enable support for Python.

### Ruby

When this is enabled, the required libraries and binaries will be copied from the source to enable support for Ruby.

### Custom TCP stack settings

This checkbox modifies the settings in the `sysctl` configuration file to possibly improve tcp performance. 

The workflow modifies the file at this location on the NetInstall image:

`/etc/sysctl.conf`

### Disable wireless support

This checkbox disables the kernel extension for the AirPort card in the NetBoot image.

### Use SMB1 protocol by default

This forces the SMB-service in the NetInstall image to connect using SMB v1 instead of v2 in OS X 10.9

### Use custom DeployStudio Runtime background image

This setting lets you include a custom background image when using the DeployStudio runtime.