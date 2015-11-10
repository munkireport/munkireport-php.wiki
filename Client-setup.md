Munkireport is versatile in how you are able to add client machines to the reporting server. The manual option is used mostly for testing; the next two methods are the recommended way to distribute the setup to client machines. You can use either the **nopkg** or **pkg** option - you should not use both.

### Setting up a client manually

To verify that your reporting server is setup correctly, on a client machine, run the following:

1. Open Terminal.app
2. Type: `sudo /bin/bash -c "$(curl -s http://example.com/index.php?/install)"`

### Setting up clients with munki (nopkg)

When the manual test above goes well, you can add a pkginfo (nopkg install) file to your munki repo:

1. Download the pkginfo file
`curl -s http://example.com/index.php?/install/plist -o ~/Desktop/MunkiReport.plist`
2. Copy `MunkiReport.plist` into your Munki repository (in your pkgsinfo directory).
3. Run `makecatalogs`, and be sure to add it to a manifest as well.

### Setting up clients with munki (pkg)

With the release of [v2.2.0](https://github.com/munkireport/munkireport-php/releases/tag/v2.2.0) we can create an installer package using the following:

1. Create the installer `bash -c "$(curl http://example.com/index.php?/install)" bash -i ~/Desktop`
2. Run `/usr/local/munki/munkiimport ~/Desktop/munkireport-2.2.0.pkg` (changing the version number as needed).
3. Run `makecatalogs`, and be sure to add the newly imported package to a manifest.

Note: There is also an AutoPkg recipe for creating munkireport packages, you can read more on how to setup those on [[AutoPkg for MunkiReport]].


### Advanced client setup

When Munkireport is installed on the client, 3 directories are generated:

1. `preflight.d` - this directory is used by munkireport to run scripts on preflight, it contains at least `submit.preflight`. Scripts that exit with a non-zero status will not abort the run.
3. `preflight_abort.d` - this directory is empty and can be used for additional scripts that check if managedsoftwareupdate should run. Scripts that exit with a non-zero status will abort the run.
4. `postflight.d` - this directory is empty and can be used for additional scripts that should run on postflight.

All scripts have a timeout limit of 10 seconds, after that they're killed.