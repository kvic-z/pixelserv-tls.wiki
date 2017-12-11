## Prepare your Root CA cert

_pixelserv-tls_ requires a CA cert to serve requests over HTTPS. Assume OpenSSL already installed in your systems. Execute the following statements in shell:

* `cd /opt/var/cache/pixelserv`
* `openssl genrsa -out ca.key 1024`
* `openssl req -key ca.key -new -x509 -days 3650 -sha256 -extensions v3_ca -out ca.crt -subj "/CN=Pixelserv CA"`

This creates a 1024-bit CA cert in `/opt/var/cache/pixelserv`.

**WARNING**

You may want to backup `ca.crt` and `ca.key` to another PC or directory. This will save you lots of hassle on re-importing a new CA certificate into client devices if the original CA certificate in `/opt/var/cache/pixelserv` is lost or damaged.

## Import ca.crt into Clients

Importing `ca.crt` on clients is not mandatory but recommended. Clients without `ca.crt` will continue to interact gracefully with pixelserv-tls.

#### iOS

Email yourself `ca.crt`. Open mailbox on your iOS device, and click on the attachment. Then follow the instructions. Here is a [tutorial](https://www.ibm.com/support/knowledgecenter/en/SSHS8R_7.0.0/com.ibm.worklight.installconfig.doc/admin/t_installing_root_CA_iOS.html) by IBM.

Since iOS 10.3, user created CA certificate requires a toggle to let iOS trust the certificate. Go to `Settings > General About > Certificate Trust Settings`. Under `Enable full trust for root certificates`, turn on trust for your pixelserv-tls CA certificates. This tip is provided by @jrmwvu04 on snbforums.

#### Android

Email yourself the CA cert as attachment. Double click on the attachment and follow the instructions. The CA cert will be imported in the `User` category, and properly recognised by Android OS.

#### MacOS

Use Keychain Access to import the CA certificate into `System` Keychain.

Old instructions which may no longer be necessary for recent versions of macOS.

In Terminal, type
* `sudo security add-trusted-cert -d -r trustRoot -k /System/Library/Keychains/SystemRootCertificates.keychain ca.crt`

Note: since OS X El Capitan, System Integrity Protection need to be disabled first. Reboot, then run the above command line. System Integrity Protection can be enabled afterward. Here is a [SIP tutorial](http://osxdaily.com/2015/10/05/disable-rootless-system-integrity-protection-mac-os-x/) to disable/enable System Integrity Protection. `ca.crt` need to be re-added after every OS update unfortunately.

Note: With the release of macOS Sierra, re-adding the CA after OS update is no longer required. 

#### Windows

Chrome/IE/Edge uses CA certificates from Windows system-wide repository. Follow this [Windows guide](https://support.comodo.com/index.php?/comodo/Knowledgebase/Article/View/636/17/) carefully to add ca.cert into the system-wide Root CAs.

Firefox manages its own repository of CA certificates. Follow this [Firefox guide](https://wiki.wmtransfer.com/projects/webmoney/wiki/Installing_root_certificate_in_Mozilla_Firefox).

#### ChromeOS

Follow this [guide](https://support.securly.com/hc/en-us/articles/206081828-How-to-manually-install-the-Securly-SSL-certificate-in-Chrome).

#### Ubuntu Linux

Perhaps apply to Debian too. Follow this [guide](https://askubuntu.com/a/94861).