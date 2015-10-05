## Required Settings
There are no required settings in the tab Options.

## Settings

### Disable WiFi
This checkbox disables the WiFi Kernel Extensions from the NetBoot image which result in WiFi being disabled.

This setting will force an update of the Kernel Caches.

### Disable Bluetooth
This checkbox disables the Bluetooth Kernel Extensions from the NetBoot image which result in Bluetooth being disabled.

This setting will force an update of the Kernel Caches.

### Include Ruby
When this is enabled, the required libraries and binaries will be extracted from the source to enable support for Ruby.

### Include Python
When this is enabled, the required libraries and binaries will be extracted from the source to enable support for Python.

### Include SystemUIServer
This setting will extract the required frameworks and binaries from the source and start the SystemUIServer before your main application starts.

The following Menu Extras are included:
* WiFi (If not [disabled](https://github.com/NBICreator/NBICreator/wiki/Options#disable-wifi))
* Clock
* Keyboard Layout
* Battery

### Put display to sleep after
This slider works just like the slider in system preferences, and set the timeout of inactivity after the screen will automatically turn off.

### Remote Management
If you enter a username AND password, this will enable remote management of the NetInstall image when booted. You can connect using either a VNC client or Apple Remote Desktop.

### Use a Network Time Server
If the checkbox is enabled and a valid IP or hostname is entered in the Network Time Server text field, this will configure the NetInstall image to use the selected Time Server(s).

If you want to add more than one Network Time Server, separate each host with a comma:

    time.apple.com, time.euro.apple.com