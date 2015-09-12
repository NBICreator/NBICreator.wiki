## Workflow keep failing.
Currently in beta, all features are not completely developed, so if a problem occurs there may not be any checks to see if something failed.

A good remedy is to try and empty the NBICreator Cache folder. Open Preferences from within the Application and press *Clear Cache* to clear the cache and start clean.

## Helper won't install when I click install/upgrade.
If the install/upgrade helper button doesn't go away after you klicked and authenticated, there could be a problem with the code signing caching of this helper within your system. Normally a reboot will fix this as the kernel clears the currently cached code signing information from memory.

Example log messages from `system.log`:

    kernel[0]: proc 24718: load code signature error 2 for file "com.github.NBICreatorHelper"
    kernel[0]: CODE SIGNING: cs_invalid_page(0x105aad000): p=24718[com.github.NBICr] final status 0x2000000, allowing (remove VALID) page
    kernel[0]: CODE SIGNING: cs_invalid_page(0x10ed03000): p=24730[smd] final status 0x3004a00, denying page sending SIGKILL
    kernel[0]: CODE SIGNING: process 24730[smd]: rejecting invalid page at address 0x10ed03000 from offset 0x0 in file "/Library/PrivilegedHelperTools/com.github.NBICreatorHelper" (cs_mtime:1439493755.0 != mtime:1440588428.0) (signed:1 validated:1 tainted:1 wpmapped:0 slid:0)