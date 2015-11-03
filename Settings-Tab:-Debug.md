## Required Settings
There are no required settings in the tab Debug.

## Settings

### Always boot in verbose mode

This checkbox will add the `-v` flag to the `Kernel Flags` key in the **com.apple.Boot.plist** file.

That causes the NetInstall image to always boot as if you hold down Command-V (Verbose Boot).

### Make NetInstall images Read/Write

This checkbox will create a sparseimage disk image and add a symbolic link from `NetInstall.dmg` to the sparseimage. That will enable you to mount the disk image as read/write and make any modifications without converting it.

This will cause the resulting disk image to be slightly larger as the sparseimage format doesn't perform the same compression as the default read only version.

**NOTE:** If you use a NetBoot server other that Apple's, it may not support the use of a symbolik link. Then you have to enable the next checkbox as well: [Rename sparseimage to dmg instead of creating a symbolic link](https://github.com/NBICreator/NBICreator/wiki/Settings-Tab%3A-Debug/#Rename sparseimage to dmg instead of creating a symbolic link)

#### Rename sparseimage to dmg instead of creating a symbolic link

This checkbox will cause the resulting `NetInstall.sparseimage` to be renamed to `NetInstall.dmg`. This setting is used to support NetBoot servers that doesn't follow symbolic links or can't server netinstall disk images.

**NOTE:** When the sparseimage is renamed with a `.dmg` file extension it will **NOT** be mounted as read/write by Finder. When you need to make changes you have to change the disk image file extension back to `.sparseimage`

### Include Console.app

This checkbox will add Console.app (and it's dependencies) to the Utilities folder in your NetBoot image. It also add's the Console.app to the Utilities menu in the OS X Installer application.

#### Launch behind main application

Enable this checkbox if you want to have a log window behind your main restore application (Imagr etc.).

This setting will open `system.log` in Console.app behind the restore application.