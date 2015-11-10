Setting up a client manually
---

Now you can setup a client to test if all is ok:

1. Open Terminal.app
2. Type: `sudo /bin/bash -c "$(curl -s http://example.com/index.php?/install)"`


Setting up clients with munki
---

When the client reporting goes well, you can create an installer package using the following:

1. Create the installer `bash -c "$(curl http://example.com/index.php?/install)" bash -i ~/Desktop`
2. Run `/usr/local/munki/munkiimport ~/Desktop/munkireport-2.2.0.pkg` (changing the version number as needed).
3. Run `makecatalogs`, and be sure to add the newly imported package to a manifest.

Note: There is also an AutoPkg recipe for creating munkireport packages, you can read more on how to setup those on [Setup AutoPkg for munkireport](autopkg.md)


Advanced client setup
---

When Munkireport is installed on the client, 3 directories are generated:

1. `preflight.d` - this directory is used by munkireport to run scripts on preflight, it contains at least `submit.preflight`. Scripts that exit with a non-zero status will not abort the run.
3. `preflight_abort.d` - this directory is empty and can be used for additional scripts that check if managedsoftwareupdate should run. Scripts that exit with a non-zero status will abort the run.
4. `postflight.d` - this directory is empty and can be used for additional scripts that should run on postflight.

All scripts have a timeout limit of 10 seconds, after that they're killed.