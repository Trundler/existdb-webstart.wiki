# notes

## Java Webstart

With the following command the Java Webstart cache can be made empty: `javaws -clearcache -uninstall` 

## Security: MacOSX

Because the JAR files from this Java Webstart application have been signed with an official [Comodo](https://www.instantssl.com/code-signing-certificate.html) certificate, the application can be started without any annoying security warnings. However, for security reasons macOS does not allow (anymore) to directly open and use the JNLP file that is used to download and start the application.

Specific for macOS the following steps must be made to successfully start the application:

* Click on icon, JNLP file is downloaded
[[images/dashboard.png]]

* Do not click directly on the downloaded JNLP file! Instead, open the Download directory and click with right mouse button on `Open` or `Open With`
[[images/open_with_webstart.jpg]]

* Confirm it is OK to open the JNLP file
[[images/open_unidentified.png]]

* The Webstart security dialog pops-up. The application has been signed by "weXsol", and there are no red warning signs: The application is from a trusted source!
[[images/security_information.png]]

## Security: self signed certificates

When an application is signed with an untrusted certificate (e.g. a self signed certificate), webstart will block starting application when it is downloaded from a webserver. To work around this feature, add the server to a list of trusted webservers: 
[[images/controlpanel.png]]