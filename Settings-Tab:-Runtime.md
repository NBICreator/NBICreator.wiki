## Required Settings
Every workflow require the following settings to create a functional DeployStudio image:

* [Bonjour or Static host](https://github.com/NBICreator/NBICreator/wiki/Settings-Tab%3A-Runtime#bonjour-or-static-host)

## Settings

### Bonjour or Static host

You need to select how the Runtime applications should connect to the DeployStudio host. 

If you have a static IP or hostname, you can enter those in the `Preferred` and `Alternative` combo box fields. Or if you're NetBoot image will be used in an environment where you doesn't know the hostname of the server, and you have verified that the bonjour broadcasting will reach the computers that will NetBoot, you can select to use Bonjour to find the DeployStudio servers hostname and/or IP.

### Custom Title

The text entered in this text field will be displayed at the top of the runtime window.

### Display Server/Runtime versions mismatch alerts

This checkbox will disable the version alert shown if the NetInstall image contains a different DeployStudio Runtime version than the DeployStudio Server.

### Display Runtime log window by default

If this checkbox is enabled, a log window will be displayed behind the Runtime application showing the progress of your workflows.

### Display Sleep

Enter the number of minutes of inactivity after the screen will automatically turn off. By entering 0 or disabling the checkbox, the screen will never turn off because of inactivity.

### Automatic Reboot

If you enable this setting, you can enter a time in seconds after the workflow completes that the NetBooted computer automatically reboots. If this is disabled, the computer needs to be rebooted manually.