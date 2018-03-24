## Generate your Pixelserv CA cert

_pixelserv-tls_ requires a CA cert to serve requests over HTTPS. Assume OpenSSL already installed in your system. Issue the following commands:

* `cd /opt/var/cache/pixelserv`
* `openssl genrsa -out ca.key 1024`
* `openssl req -key ca.key -new -x509 -days 3650 -sha256 -extensions v3_ca -out ca.crt -subj "/CN=Pixelserv CA"`

This creates a 1024-bit CA cert valid for ten years. This will be your Pixelserv CA cert, unique to and solely owned by you. Only you know and possess the private key as in `ca.key`.

**CAUTION**

You may want to backup `ca.crt` and `ca.key`. This will save you from generating and importing a new CA cert on client devices in the event that the original CA cert files in `/opt/var/cache/pixelserv` are damaged.

## Import Pixelserv CA on client devices

Importing your CA cert on clients is not mandatory but recommended. Your Pixelserv CA cert is available through URL `http://pixelserv ip/ca.crt`.

### iOS and Android

* Open your browser and visit `http://pixelserv ip/ca.crt`. 
* Follow the prompt to finish the installation.

**CAUTION**

Since iOS 10.3, a user-installed CA cert requires enabling trust explicitly. 

* Go to `Settings > General About > Certificate Trust Settings`. 
* Under `Enable full trust for root certificates`, turn on trust for Pixelserv CA.

This tip is provided by @jrmwvu04 on snbforums.

### MacOS

1. Open your browser and visit `http://pixelserv ip/ca.crt`. 
2. Go to your download directory and locate the file `ca.crt`.
3. Double click on `ca.crt' to start Keychain import wizard.
4. Select keychain "system" and click "Add". Follow the prompt to finish the installation.
5. Open Keychain Access and go to select keychain "System".
6. Locate "Pixelserv CA" and double click to the CA cert.
7. Expand "Trust" and select "Always Trust" for "When using this certificate:"
8. Close the window and follow the prompt to finish setting update. 

### Windows

Chrome/IE/Edge uses CA certificates from Windows system-wide repository. Follow this [Windows guide](https://support.comodo.com/index.php?/comodo/Knowledgebase/Article/View/636/17/) carefully to add ca.cert into the system-wide Root CAs.

Firefox manages its own repository of CA certificates. Follow this [Firefox guide](https://wiki.wmtransfer.com/projects/webmoney/wiki/Installing_root_certificate_in_Mozilla_Firefox).

### ChromeOS

Follow this [guide](https://support.securly.com/hc/en-us/articles/206081828-How-to-manually-install-the-Securly-SSL-certificate-in-Chrome).

### Ubuntu Linux

Perhaps apply to Debian too. Follow this [guide](https://askubuntu.com/a/94861).