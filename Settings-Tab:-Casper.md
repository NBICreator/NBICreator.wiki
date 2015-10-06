## Required Settings
The Casper workflow require the following settings to create a functional NetInstall image:

*[Casper Imaging App](https://github.com/NBICreator/NBICreator/wiki/Settings-Tab:-Casper#casper-imaging-app)

## Settings

### Casper Imaging App
This setting takes the path to the Casper Imaging app to include inte the NetInstall image.

#### Enable Casper Imaging Debug Mode
If this checkbox is enabled, it creates a folder called `debug` within the Casper Imaging app's support folder:

    /Applications/Casper Imaging.app/Contents/Support/debug

### JSS URL
If you enter a JSS URL, Casper Imaging will automatically connect to that server instead of showing the Connect to JSS dialog.

### JSS Certificate - Allow Invalid Certificate
If you enable this checkbox, the Casper Imaging app will not prompt you to accept a certificate that in some way is not trusted. Use this setting if you have have a self-signed certificate on your JSS.