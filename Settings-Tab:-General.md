## Required Settings
Every workflow require the following settings to create a functional NetInstall image:

* [Name](https://github.com/NBICreator/NBICreator/wiki/Settings-Tab%3A-General#name)
* [Index](https://github.com/NBICreator/NBICreator/wiki/Settings-Tab%3A-General#index)
* [Destination](https://github.com/NBICreator/NBICreator/wiki/Settings-Tab%3A-General#destination)

## Settings

### Name
The **Name** field will set the file name of the resulting NBI, with _.nbi_ added as file extension.

The name entered will also set the _Name_ key in the **NBImageInfo.plist** file. This key is read by the NetBoot Server to display the name of the NetBoot image to the client. Therefore this name will be seen in the Startup Disk preference pane, or in the Startup Manager when booted while holding down the Option key. 

This field support the use of [Variables](https://github.com/NBICreator/NBICreator/wiki/Variables).

### Index
The **Index** field will set the _Index_ key in the **NBImageInfo.plist** file. This key is read by the NetBoot server to differentiate between NetBoot images. There are two ranges in which the index tells the server if it's a NetBoot image that is shared between multiple servers for load balancing, or if it's a NetBoot image local to this server.

From the [bootpd(8)](https://developer.apple.com/library/mac/documentation/Darwin/Reference/ManPages/man8/bootpd.8.html) man page:

    1 ..... 4095   Image is local to this server.
    4096 .. 65535  Image is global and may appear on multiple servers, used for load-balancing.

This field support the use of the [Index-Variables](https://github.com/NBICreator/NBICreator/wiki/Variables#index).

### Protocol
The **Protocol** popup button will set the _Type_ key in the **NBImageInfo.plist** file. This key is read by the NetBoot server to determine what mechanism it should use to deliver the image to the client.

There are two options available:
* NFS
* HTTP

### Localization
Localization is broken up into the following three popup menus:

##### Language
This setting will set the preferred language for the NetBoot image. Depending on the localization support of the NetInstall tool you will use, your choice may not be supported.

If you include SystemUIServer, then the language setting will determine what language it's menus are displayed in.

##### Time Zone
If you include SystemUIServer, this will set the status bar clock to display the time in the selected time zone.

##### Keyboard Layout
This will select the keyboard layout for the NetBoot image. If you also include SystemUIServer, you can easily change the current Keyboard Layout using the Keyboard Layout Menu Extra.

### Availability
Availability are two checkboxes that determine how the NetBoot server should handle the NetBoot image.

##### Enabled
This setting will normally always be set to on, as it tells the NetBoot server whether this image should be available to clients to boot from.

##### Default
This setting is a little special as you normally select which NetBoot image is the default from your NetBoot server. This checkbox let you enable your current image as a default NetBoot image, however if you already have another default NetBoot image, both will be set to default and that may not be what you expect.

### Description
The **Description** field will set the _Description_ key in the **NBImageInfo.plist** file. This key is only used by the NetBoot server to show a description of the NetBoot image in the service interface.

This field support the use of [Variables](https://github.com/NBICreator/NBICreator/wiki/Variables).

### Destination
This is the file path where the completed NetBoot image will be saved.