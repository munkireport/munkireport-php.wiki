MunkiReport is versatile in how you are able to add client machines to the reporting server. The manual option is used mostly for testing; the next method is the recommended way to distribute the setup to client machines.

## Manual Install

**Note:** Use only for testing purposes.

### Command Line

The simplest form to install the client scripts is to run the following lines on the client:

```sh
sudo /bin/bash -c "$(curl -s https://example.com/index.php?/install)"
```

This will download the installscript with curl and run it with root privileges. The install script will download all additional reporting scripts and configure the client to report back to your munkireport server.

### GUI

1) Go to MR install page. (https://example.com/index.php?/install)
2) Copy and paste the install script from the web page. Save as `mr_client_install.sh`
3) Run it locally. Open Terminal. Type `sh` and drag and drop the script you've saved. 

## Generate an Installer Package (pkg)

When the manual test above goes well, you can create an installer package by running the following package:

```sh
/bin/bash -c "$(curl https://example.com/index.php?/install)" bash -i ~/Desktop
```

You will end up with a MunkiReport installer package on your desktop (`~/Desktop/munkireport-x.x.x.pkg`) You can then distribute this package with your favorite distribution mechanism.

### Installer package from macOS Server

When the MunkiReport server is on macOS Server you may get 403 errors and failures with the above cURL command.

You will need to edit the file: /Library/Server/Web/Config/apache2/httpd_server_app_conf
and change:

```AddHandler cgi-script .cgi .pl .rb .py```

to

```AddHandler cgi-script .cgi .pl .rb```

Then restart the Web Services in the macOS Server GUI by turning it OFF and then ON again.

## Generate an Installer Package with Version Override

If you need to push out a new version to your clients (maybe you changed some client side options in the configuration), but the version of munkireport has not changed, you can override the version using the `-v` flag:

```sh
bash -c "$(curl https://example.com/index.php?/install)" bash -v 3.3.1.20181201 -i ~/Desktop
```

This will result in `~/Desktop/munkireport-3.3.1.20181201.pkg`

You can import this package into munki which will pick up the new version number.

## AutoPkg

There is also an AutoPkg recipe for creating MunkiReport packages, you can read more on how to setup those on [AutoPkg for MunkiReport](AutoPkg).

## Advanced Client Setup

When MunkiReport is installed on the client, 3 directories are generated:

1. `preflight.d` - this directory is used by MunkiReport to run scripts on preflight, it contains at least `submit.preflight`. Scripts that exit with a non-zero status will not abort the run.
2. `preflight_abort.d` - this directory is empty and can be used for additional scripts that check if managedsoftwareupdate should run. Scripts that exit with a non-zero status will abort the run.
3. `postflight.d` - this directory is empty and can be used for additional scripts that should run on postflight.

All scripts have a timeout limit of 10 seconds, after that they're killed.

## Uninstall MunkiReport

To uninstall MunkiReport just remove the installed files:

```sh
sudo rm /usr/local/munki/munkilib/reportcommon.*
sudo rm /usr/local/munki/munkilib/purl.*
sudo rm /usr/local/munki/munkilib/phpserialize.* 
sudo rm -r /usr/local/munki/preflight*
sudo rm -r /usr/local/munki/postflight*
sudo rm /usr/local/munki/report_broken_client
sudo rm -f /usr/local/munki/smckit
sudo rm -rf /usr/local/munki/munkireport*
sudo rm /Library/Preferences/MunkiReport.plist
sudo pkgutil --forget com.github.munkireport
```

## Troubleshooting client scripts

Basic troubleshooting for new client setups: 
1) Go to MR install page. http://munkireport.your.org/install
2) Copy and paste the install script from the web page. Save as MR-install.sh
3) Run it locally. Open Terminal. Type "sh" and drag and drop the script you've saved. 
4) Test. 

If that works then make a package maybe if that works. Or make your own with munkipkg or other methods