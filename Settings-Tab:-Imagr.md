## Required Settings
The Imagr workflow require the following settings:

* [Imagr Version](https://github.com/NBICreator/NBICreator/wiki/Settings-Tab%3A-Imagr/#imagr-version)
* [Configuration URL](https://github.com/NBICreator/NBICreator/wiki/Settings-Tab%3A-Imagr/#configuration-url)

## Settings

### Imagr Version
Select the version of Imagr.app to be included in the NetInstall image. 

| Imagr Version  | Description                                                   |
|:---------------|:--------------------------------------------------------------|
| Latest Release | Latest release will be downloaded from Imagr GitHub page      |
| Local Version  | A local copy of an Imagr application will be used             |
| Git Branch     | Download and build latest commit of selected GitHub branch    |
| Version Number | Download selected version from the Imagr GitHub Releases page |

### Configuration URL
This is the complete URL to the configuration plist hosted on your web server. This field sets the `serverurl` key in the Imagr.app Application preferences.

Example:

    http://192.168.0.1/imagr_configuration.plist

Read more about this on the Imagr wiki: [App Config](https://github.com/grahamgilbert/imagr/wiki/App-Config)

### Reporting URL
This is the complete URL to the Imagr-server to receive the reporting notifications. This field sets the `reporturl` key in the Imagr.app Application preferences.

Example:

    http://192.168.0.1/reporting

Read more about this on the Imagr wiki: [Reporting](https://github.com/grahamgilbert/imagr/wiki/Reporting#http)

### Syslog Server URI
Here you can enter the URI to a syslog server to receive logging from the Imagr application. This field sets the `syslog` key in the Imagr.app Application preferences.

Example:

    syslog://192.168.0.1:514/?transport=UDP&facility=local7

Read more about this on the Imagr wiki: [Reporting](https://github.com/grahamgilbert/imagr/wiki/Reporting#syslog)