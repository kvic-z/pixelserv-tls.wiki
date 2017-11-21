### Prepare your Root CA cert

_pixelserv-tls_ requires a Root CA cert to run. Assume OpenSSL already installed in your systems. Execute the following statements in a command shell:

* `cd /opt/var/cache/pixelserv`
* `openssl genrsa -out ca.key 1024`
* `openssl req -key ca.key -new -x509 -days 3650 -sha256 -extensions v3_ca -out ca.crt -subj "/CN=Pixelserv CA"`

These create a 1024-bit CA cert with Common Name "Pixelserv CA" in `/opt/var/cache/pixelserv`.

### Import ca.crt into Clients

Note that installation of `ca.cert` on client OS is not mandatory but recommended. Clients without `ca.crt` will interact smoothly with pixelserv-tls.

#### iOS

Multiple ways to get it done. The simplest is to email yourself `ca.crt`. Go to your iOS device. Click on the attachment and follow the instructions.

Here is a [guide by IBM] that provides a bit more details.

Since iOS 10.3 update, user-added root CA is no longer trusted by default. To fix, go to Settings > General About > Certificate Trust Settings. Under "Enable full trust for root certificates," turn on trust for your pixelserv-tls root CA. (Tips by jrmwvu04@snbforums)

#### Android

Email yourself the CA cert as attachment. Double click on the attachment and follow on-screen instructions to import the certificate. I found this way the CA cert will be imported in "User" category instead of "System" category. That's no problem as the CA cert is still properly recognized. If people insist on importing into "System" certificates, try this [Android guide].

#### MacOS

In Terminal, type
* `sudo security add-trusted-cert -d -r trustRoot -k /System/Library/Keychains/SystemRootCertificates.keychain ca.crt`

Note: since OS X El Capitan, System Integrity Protection need to be disabled first. Reboot, then run the above command line. System Integrity Protection can be enabled afterward. Here is a [SIP tutorial] to disable/enable System Integrity Protection. `ca.crt` need to be re-added after every OS update unfortunately.

Note: since the release of macOS Sierra, re-adding the root CA is no longer required after every minor OS update. 

#### Windows

Chrome/IE/Edge uses Root CA certs from Windows system-wide repository. Follow this [Windows guide] carefully to add ca.cert into the system-wide Root CAs.

Firefox manages its own repository of Root CAs. Follow this [Firefox guide] only if you also run Firefox.
