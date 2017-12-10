# notes

## Java Webstart

With the following command the Java Webstart cache can be made empty: `javaws -clearcache -uninstall` 

## Security: MacOSX

Steps:

* Prepare webstart : allow download from server
[[images/controlpanel.png]]

* Click on icon, JNLP file is downloaded
[[images/dashboard.png]]

* Do not click directly on the downloaded JNLP file! Instead, open the Download directory and click with right mouse button on `Open` or `Open With`
[[images/open_with_webstart.jpg]]

* Confirm it is OK to open the JNLP file
[[images/open_unidentified.png]]

* The Webstart security dialog pops-up. The application has been signed by "weXsol", and there are no red warning signs: The application is from a trusted source!
[[images/security_information.png]]