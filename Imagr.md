#### Description
Imagr is an application that runs in a NetInstall image to help restore disk images and install packages on a volume.

To read more, visit the projects page on GitHub: [Imagr](https://github.com/grahamgilbert/imagr)

**Note**: Imagr will not work by itself, it needs a web server to serve the content it uses. NBICreator will only help to create a complete NetInstall image with the Imagr application and all required dependencies included. The web server will have to be set up separately.

#### Sources
Imagr is bui

#### Settings
The following settings are available for Imagr NetBoot sets:
##### General
See this page for details about general settings: [[General]]

##### Options
See this page for details about option settings: [[Options]]

##### Imagr Settings
Imagr only require two settings to create a functional Imagr NetBoot set:

###### Imagr Version
Select what version should be included in the NetBoot set. If you select LatestRelease

| Imagr Version    | Description             |
|:-----------------|:------------------------|
| `Latest Release` | The latest release will be downloaded from Imagr GitHub releases page |
| `Local Version`  | A local copy of an Imagr application will be used |
| `Version Number` | The selected version will be downloaded from Imagr GitHub releases page |