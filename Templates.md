Templates are used to save your configured settings for future access in the template pop up menu. This enables you to have multiple configurations saved and removes the need to write down or remember your configuration.

## Template File Extensions
NBICreator registers two different file extension with your system to enable easy import and use through double click.

* .nbictemplate
* .nbicbundle

#### nbictemplate
This file contains all the settings you have configured in the GUI. It is just a normal property list file with a special extension to denote that it's content conforms to what the application expects.

#### nbicbundle
This file is a bundle which appears as a single file in the Finder, but actually is a folder that contains your nbictemplate-file and also any additional resources you have used for that template.

These are currently stored in a nbicbundle:

    * Installer Packages
    * Custom Background Images

## Template Location
Templates are stored in the current users' Application Support directory

    ~/Library/Application Support/NBICreator/Templates

Each workflow has their own sub-folder in which NBICreator will search for templates to populate the template pop up menu in the application.

## Template Keys
The template file is a standard property list file but with a different file extension. Many settings are shared for all workflows but there are also some settings that are unique to each workflow. Those settings are always prefixed with the workflow name.

This is a list of all available settings keys and their use:

## General
| Key        | Type       | Description                                |
|:-----------|:-----------|:-------------------------------------------|
| `Name`     | String     | Name visible in the pop up menu            |
| `Type`     | String     | What workflow this template configures     |
| `Version`  | String     | Template format version                    |
| `Settings` | Dictionary | Dict that holds all NetInstall image settings |

## Settings
| Key                     | Type    | Description                                   |
|:------------------------|:--------|:----------------------------------------------|
| `ARDLogin`              | String  |         |
| `ARDPassword`           | String  |         |
| `Certificates`          | Array   |         |
| `Default`               | Boolean | Sets the key '' in NBImageInfo to true        |
| `Description`           | String  | Sets the key '' in NBImageInfo to description |
| `DestinationFolder`     | String  | Folder where the finished NBI will be saved   |
| `DisableWiFi`           | Boolean |         |
| `DisplaySleep`          | Boolean |         |
| `DisplaySleepMinutes`   | String  |         |
| `Enabled`               | Boolean |         |
| `Icon`                  | String  |         |
| `IncludeSystemUIServer` | Boolean |         |
| `Index`                 | String  |         |
| `IsNBI`                 | Boolean |         |
| `KeyboardLayoutName`    | String  |         |
| `Language`              | String  |         |
| `Name`                  | String  |         |
| `NetworkTimeServer`     | String  |         |
| `Packages`              | Array   |         |
| `Protocol`              | String  |         |

## DeployStudio
| Key                     | Type       | Description                                |
|:------------------------|:-----------|:-------------------------------------------|
| `CustomBackgroundImage` | String     |  |


## Imagr
| Key                     | Type     | Description   |
|:------------------------|:---------|:--------------|
| `BackgroundImage`       | String   |               |
| `ImagrConfigurationURL` | String   |               |
| `ImagrLocalVersionPath` | String   |               |
| `ImagrReportingURL`     | String   |               |
| `ImagrUseLocalVersion`  | Boolean  |               |
| `ImagrVersion`          | String   |               |
| `NBICreationTool`       | String   |               |
| `UseBackgroundImage`    | Boolean  |               |