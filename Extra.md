## Required Settings
There are no required settings in the tab Extra.

## Settings

### Certificates
Here you can add any certificate you want to import in the System.keychain on your NetBoot Image.

This feature is still experimental and not fully tested, just implemented for further testing, so anything you discover while using it, please open a issue here on GitHub so I can resolve it.

Currently only accepts DER encoded certificates.

Converting PEM encoded certificates to DER:

    openssl x509 -outform der -in certificate.pem -out certificate.der

### Packages
Here you can add any installer packages you want to install to the system in your NetBoot image.

Depending on how the NetBoot Image is structured, the system image may be included in a wrapper image and mounted on boot. These packages will always install to the system image, not the wrapper.

Since this is installing directly to an image, the package NEEDS to be suitable for that kind of installation. Refer to this guide on the [AutoDMG] (https://github.com/MagerValp/AutoDMG) wiki to determine if the package you want to include will work: [Packages Suitable for Deployment] (https://github.com/MagerValp/AutoDMG/wiki/Packages-Suitable-for-Deployment)