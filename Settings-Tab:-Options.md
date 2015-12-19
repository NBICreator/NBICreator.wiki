## Required Settings
There are no required settings in the tab Options.

## Settings

### Disable WiFi
This checkbox disables the kernel extension for the AirPort card in the NetBoot image.

_This setting will force an update of the kernel cache._

### Disable Bluetooth
This checkbox disables the Bluetooth kernel extensions from the NetBoot image which result in Bluetooth being disabled.

_This setting will force an update of the kernel cache._

### Include Ruby
When this is enabled, the required libraries and binaries will be extracted from the source to enable support for Ruby.

### Include Python
When this is enabled, the required libraries and binaries will be extracted from the source to enable support for Python.

### Include SystemUIServer
*NOTE: This setting has been known to cause issues with scripts that creates a UI using Pashua or CocoaDialog, and might interfere with other added dependencies. Please try removing this setting if you encounter any issues in your NBI*

This setting will extract the required frameworks and binaries from the source and start the SystemUIServer before your main application starts.

The following Menu Extras are included:
* WiFi (If not [disabled](https://github.com/NBICreator/NBICreator/wiki/Settings-Tab:-Options#disable-wifi))
* Clock
* Keyboard Layout
* Battery

### Put display to sleep after
This slider works just like the slider in system preferences, and set the timeout of inactivity after the screen will automatically turn off.

### Remote Management
If you enter a username AND password, this will enable remote management of the NetInstall image when booted. You can connect using either a VNC client or Apple Remote Desktop.

### Use a Network Time Server
If the checkbox is enabled and you entered valid IP and/or hostnames, this will configure the NetInstall image to use the selected Network Time Server(s).

##### Multiple NTP hosts
If you want to add multiple hosts, separate them using comma `,`

Whitespace before or after a host or IP will be ignored.