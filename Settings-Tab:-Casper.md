## Required Settings
The Casper workflow require the following settings:

* [Casper Imaging App](https://github.com/NBICreator/NBICreator/wiki/Settings-Tab:-Casper#casper-imaging-app)

## Settings

### Casper Imaging App
This setting requires you to select the path to a local copy of `Casper Imaging.app` to include in the NetInstall image.

#### Enable Casper Imaging Debug Mode
If this checkbox is enabled, it creates a folder called `debug` within the `Casper Imaging.app` support folder:

    /Applications/Casper Imaging.app/Contents/Support/debug

### JSS URL
If you enter a JSS URL, Casper Imaging will automatically connect to that server at runtime instead of showing the 'Connect to JSS' dialog.

### JSS Certificate - Allow Invalid Certificate
If you enable this checkbox, the `Casper Imaging.app` will not prompt you to accept a certificate that in some way is not trusted. Use this setting if you have have a self-signed certificate on your JSS.