## Required Settings
The Imagr workflow require the following settings to create a functional NetInstall image:

* [Imagr Version](https://github.com/NBICreator/NBICreator/wiki/Imagr-Settings#imagr-version)
* [Configuration URL](https://github.com/NBICreator/NBICreator/wiki/Imagr-Settings#configuration-url)

## Settings

### Imagr Version

Select the version of Imagr.app to be included in the NetInstall image. 

| Imagr Version  | Description                                                |
|:---------------|:-----------------------------------------------------------|
| Latest Release | Latest release will be downloaded from Imagr GitHub page   |
| Local Version  | A local copy of an Imagr application will be used          |
| Version Number | Selected version will be downloaded from Imagr GitHub page |

### Configuration URL

This is the complete URL to the configuration plist hosted on your web server. This field sets the `serverurl` key in the Imagr.app Application preferences.

Example:

    http://192.168.0.1/imagr_configuration.plist

Read more about this on the Imagr wiki: [App Config](https://github.com/grahamgilbert/imagr/wiki/App-Config)

### Reporting URL

This is the complete URL to the Imagr-server to receive the reporting notifications. This field sets the `reporturl` key in the Imagr.app Application preferences.

Example:

    http://192.168.0.1/reporting

Read more about this on the Imagr wiki: [Reporting](https://github.com/grahamgilbert/imagr/wiki/Reporting)

### Background Image

This setting lets you include a background image when using the Imagr application. 

![Image with background image.](https://raw.githubusercontent.com/NBICreator/NBICreatorResources/master/Screenshots/NBIImagrScreenshot_Background.png)

If you only enable the checkbox and don't add a custom image it will use the default desktop for the source you're building from. It's whatever file the DefaultDesktop.jpg symbolic link points to on your current source:

    /System/Library/CoreServices/DefaultDesktop.jpg -> /Library/Desktop Pictures/...

You can also drag your own custom image on the image view to have it be the background image.

*Restoring the default image*

If you ever want to restore the default desktop image you can just right-click in the image view and select the "Restore Original Background" menu item.