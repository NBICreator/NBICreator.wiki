## Choose Workflow
First you need to select which type of NetBoot image you want to create.

* [[NetInstall]]
* [[DeployStudio]]
* [[Imagr]]

For this example we will use the [[NetInstall]] type which is the same as creating a NetInstall image using Apple's System Image Utility.

## Select Source
Depending och which workflow you choose, different source options become available. 

To create a NetInstall image, you need an OS X Installer from the Mac App Store or an InstallESD.dmg image from a recovery partition for example.

If you have an OS X Installer downloaded on your computer, you can select it from the pop-up menu or drag and drop it onto the source field.

## Configure Settings
Different settings are available for the different NBI types, but the [General](https://github.com/NBICreator/NBICreator/wiki/Settings-Tab:-General) settings tab will be the same for all NBI types as those settings are generic NBI settings and not tied to any special functions within the NBI.

*Variables*

In almost all text fields you can use certain variables to automatically populate the text with the current information. This is also a very good feature when saving your settings in a template, as you don't have to change the text when you change the source your'e building from for example.

You can click the question mark to the left below the `Name` text field to see all available variables.

*Settings Tabs*

NetInstall currently have three settings tabs:

* [General](https://github.com/NBICreator/NBICreator/wiki/Settings-Tab:-General)
* [Advanced] (https://github.com/NBICreator/NBICreator/wiki/Settings-Tab:-Advanced) (Only Trusted NetBoot Servers)
* [Post-Install](https://github.com/NBICreator/NBICreator/wiki/Settings-Tab:-Post-Install) 

If you want to know more about a particular setting, click on the settings tab name in the right menu here on the wiki to get a detailed explanation of each setting in that tab.

## Save a Template
When you have configured your NetInstall image the way you want it, you should save your settings in a template to be able to reuse them in the future without having to remember all settings and type them in again.

From the Saved Templates menu select "Save As..." and select an appropriate name for your template.

## Build
Click the `Build` button at the bottom of the application to create your NetInstall image.

If all settings are verified you, a progress window will appear that describes the current step in the build process and an overall progress bar.

When the workflow has finished you can show your finished NBI by clicking the `Show In Finder` button and copy it to your NetBoot server for testing.