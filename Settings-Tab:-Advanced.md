## Required Settings
There are no required settings in the tab Advanced.

## Settings

### Trusted NetBoot Servers

In 10.11 Apple introduced [SIP](https://support.apple.com/en-us/HT204899) which prevents NetBooting from servers that are not on your local subnet. The proper solution to this problem is to enable IP helpers in your network, but if that isn't available to you you can use a new tool in 10.11 to specifically tell the computer the IP of a Trusted NetBoot Server. [Apple Documentation](https://support.apple.com/HT205054)

If your restore tool (DeployStudio, Imagr etc.) supports adding Trusted NetBoot Servers I suggest you use their implementation instead as that is more dynamic and easier to maintain and will be available to any NetBoot image using that service.

This setting will add your selected IP:s as Trusted for the computer that boots using the current NetBoot Image.

### RAM Disks

If a tool or script you include require a directory to be writeable you can define that directory as a RAM Disk. There are two settings you need to define:

* Directory Path
* RAM Disk size (in MB)

### Background

This setting lets you include a background image when using the Imagr application. 

![Image with background image.](https://raw.githubusercontent.com/NBICreator/NBICreatorResources/master/Screenshots/NBIImagrScreenshot_Background.png)

If you only enable the checkbox and don't add a custom image it will use the default desktop for the source you're building from. It's whatever file the DefaultDesktop.jpg symbolic link points to on your current source:

    /System/Library/CoreServices/DefaultDesktop.jpg -> /Library/Desktop Pictures/...

You can also drag your own custom image on the image view to have it be the background image.

*Restoring the default image*

If you ever want to restore the default desktop image you can just right-click in the image view and select the "Restore Original Background" menu item.