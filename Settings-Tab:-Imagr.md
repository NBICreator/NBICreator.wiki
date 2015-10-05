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

### Syslog Server URI
