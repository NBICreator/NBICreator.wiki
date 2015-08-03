## Choose NBI Type
First you need to select which type of NetBoot Image you want to create. currently these types are supported:

* NetInstall
* DeployStudio
* Imagr

For this example we will use the NetInstall type which is the same as creating a NetInstall Image using Apples System Image Utility.

## Select Source
You also need a source to build your NetInstall Image from. Depending och which NBI Type you choose, different source options are available. To create a NetInstall Image you need an OS X Installer from the Mac App Store, or a NetInstall.dmg image from a recovery partition for example.

If you have an OS X Installer downloaded on your computer, you can select it from the pop-up menu or drag and drop it onto the source field.

## Configure Settings
You can then configure the settings for the NBI. Different settings are available for the different NBI Types, but the 'General' settings tab will be the same for all NBI Types as those settings a generic NBI settings and not tied to any special functions within the NBI.

In almost all text fields you can use certain variables to automatically populate the text with the current information. This is also a very good feature as you will soon save your settings in a template, and If you are using variables you don't need to change your settings when you want to create an updated NetBoot set from a new source, but still use the same settings. Then the variables will just insert the current sources values instead.

These are the General settings step by step:

Name
This is the name that will show up in the boot selector, or in the startup disk pane. This name will also be its filename.

While you type, a live preview of your changes will be show in the preview field above. You can try changing the name, and if you want, try any of these standard variables. 

%OSVERSION% - Full OS Version
%OSMAJOR%   - OS Major Version
%OSMINOR%   - OS Minor Version
%OSPATCH%   - OS Patch Version
%OSBUILD%   - OS Build
%DATE%      - Current Date

Index
This is the Index the NetBoot server will use to identify this NetBoot image. By default NBICreator will use a variable named %COUNTER% here, which is an internal counter that increments whenever you create an NBI. Therefor you can be certain that you haven't used that index before which is great if you're saving this as a template.

If you like you can also enter your own index manually.

This setting can also be changed later on the NetBoot Server.

Protocol
This is what delivery protocol the NetBoot server will use to server your NetBoot Image. You can choose between NFS or HTTP.

This setting can also be changed later on the NetBoot Server.

Availability
These checkboxes selects how the NetBoot server is going to handle your NetBoot Image.

Enabled means that this NetBoot Image will be selectable as a boot volume.
Default means that this NetBoot Image will be chosen as the default NetBoot Image on the server.

These settings can also be changed later on the NetBoot Server.

Description
This is only for your own convenience, and will only show up on the NetBoot server when you select the NetBoot Image. It's useful If you want to write a note about a special configuration etc.

Destination
This is where the finished NBI will be saved, during creation the NBI will be stored in a temporary directory and not until It's completed It will show up at the chosen folder.

## Template
When you have configured your NetBoot Image as you like it, you should save your settings in a template to be able to reuse them in the future without having to remember all settings and type them in again.

From the Saved Templates menu select "Save As..." and select an appropriate name for your template.

This is also useful if you want to send settings to another computer or back them up.

## Building and Progress
When you have saved your settings in a template you can build your NetBoot Image.

Click the Build button at the bottom of the application.

If all settings are verified you will get a new progress window describing the current step in the build process and an overall progress bar.


---

### NetBoot sets
Currently NBICreator supports three types of NetBoot sets:
* [[NetInstall]]
* [[DeployStudio]]
* [[Imagr]]

These all have different uses and include different things by default, so you have to choose the one that suits your needs. Read more about each type by clicking on their link.

In this example we will create a default NetInstall NBI, so click NetInstall on the segmented control.

// IMAGE //

### Source

Each NetBoot set also have different requirements for what source media you can use. NetInstall only accepts an OS install application downloaded from the AppStore, or an "InstallESD" disk image found inside the install application or downloaded from Apple. 

Look at the NetBoot set wiki pages to see what source media each NetBoot set accepts.

Download the version of the OS installer application from the AppStore you want to use, often you want to use the lastest version available.

NetInstall supports all OS installer applications from 10.7 and later.

When you have downloaded the OS installer application, either select it from the pop-up menu in the source field or drag and drop it there. NBI Creator will open the application and disk images inside to verify that it is a valid OS version and that it contains all required items.