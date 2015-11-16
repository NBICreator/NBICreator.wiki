If you want to remove every trace of NBICreator from your system, here is a list of the files and folders it creates and uses.

### Remove settings and templates

The application settings are stored as any other application in a plist in a users's `Preferences` folder:

* `~/Library/Preferences/com.github.NBICreator.plist`

Any templates you have saved are stored in the users `Application Support` folder:

* `~/Library/Application Support/NBICreator/Templates`

### Remove cached resources and settings

NBICreator store cached resources in two locations.

* `~/Library/Application Support/NBICreator/Resources`

In the users `Application Support` folder are downloaded settings stored used to determine what frameworks to extract for Casper and DeployStudio for example. These are stored here to be available when NBICreator is working offline.

* `~/Library/Caches/com.github.NBICreator`

In the users `Caches` folder all extracted and downloaded frameworks, applications and resources are cached if they need to be used again.

This cache-folder might get large and doesn't contain anything that can't be re-downloaded or re-extracted. You can get to this folder, and also delete it's content from within the application.

Either you open up the application preferences, there you can see how much space the current cache is occupying. And also show it in Finder or delete it completely:

![](https://github.com/NBICreator/NBICreatorResources/blob/master/Screenshots/wiki/uninstall/preferences_cacheFolderSettings.png)

There is also the possibility that you canceled an earlier workflow, or quit the application, or a bug might have caught you and the cache is corrupt. Then you might want to delete the cache before building a new NBI of the same OS and Build version.

This is most easily done by holding down the Option key when pressing the _Build_ button. This brings up an optional pre-workflow task window that lets you delete the cache folder for either the current source or the entire cache directory.

![](https://github.com/NBICreator/NBICreatorResources/blob/master/Screenshots/wiki/uninstall/buildOptions_cacheFolderSettings.png)

### Remove temporary resources

NBICreator uses the current users temporary folder for temporary storage, like when creating an NBI. The application will create a folder called `com.github.NBICreator` and store all temporary items within. 

This folder is deleted when the application quits and will be recreated when needed, but if you want to make sure, use the following command in `Terminal.app` to find the current users temporary folder:

`getconf DARWIN_USER_TEMP_DIR`

**NOTE:** The OS also automatically deletes anything in this folder that hasn't been accessed within 3 days.

### Remove application

NBICreator itself is a self-contained application, so you only have to delete the `NBICreator.app` application bundle to remove it completely.

However, if you have chosen to install the helper application to enable the ability to create NBIs, you may want to remove the helper application as well. Read below for details.

### Remove helper application

The helper application is installed by the user when clicking the "Install Helper" button within NBICreator. The installation is done by a process called SMJobBless and it installs two items on your hard drive in the following locations:

* `/Library/LaunchDaemons/com.github.NBICreatorHelper.plist`

This file creates a launchd job that registers a MachService for the application to talk to the helper tool. 

* `/Library/PrivilegedHelperTools/com.github.NBICreatorHelper`

This is the actual binary that is launched by launchd when called by the main application.