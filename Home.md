### Features

* [[Features]]
* [[Performance]]

### Installation

Munkireport is versatile in how you are able to add client machines to the reporting server. The manual option is used mostly for testing; the next two methods are the recommended way to distribute the setup to client machines. You can use either the **nopkg** or **pkg** option - you should not use both.

**Setting up a client manually**

To verify that your reporting server is setup correctly, on a client machine, run the following:

1. Open Terminal.app
2. Type: `sudo /bin/bash -c "$(curl -s http://example.com/index.php?/install)"`

**Setting up clients with munki (nopkg)**

When the manual test above goes well, you can add a pkginfo (nopkg install) file to your munki repo:

1. Download the pkginfo file
`curl -s http://example.com/index.php?/install/plist -o ~/Desktop/MunkiReport.plist`
2. Copy `MunkiReport.plist` into your Munki repository (in your pkgsinfo directory).
3. Run `makecatalogs`, and be sure to add it to a manifest as well.

**Setting up clients with munki (pkg)**

With the release of [v2.2.0](https://github.com/munkireport/munkireport-php/releases/tag/v2.2.0) we can create an installer package using the following:

1. Create the installer `bash -c "$(curl http://example.com/index.php?/install)" bash -i ~/Desktop`
2. Run `/usr/local/munki/munkiimport ~/Desktop/munkireport-2.2.0.pkg` (changing the version number as needed).
3. Run `makecatalogs`, and be sure to add the newly imported package to a manifest.

### Upgrading

If you're coming from an older version of Munkireport, here's some instructions on how to do a safe upgrade: [[How-to-upgrade]]

### Customise the interface

Sometimes you want to change some things about Munkireport so that it better represents your environment. But you don't want to apply that change every time there is an upgrade. For this you can add some customisation settings to `config.php`:

* `$conf['dashboard_layout']` allows for a different layout of the dashboard; add or delete widgets that appear on the dashboard
* `$conf['custom_css']` allows you to add a relative path to a custom css file to override the default css.
* `$conf['custom_js']` allows you to add a relative path to a custom js file to override the default css.
* `$conf['view_path']` allows you to change the directory that MR uses to search for the view files, you need to have all view files available in the new location. NOTE: If there's an upgrade that affects the view files, you need to take care of that yourself.

There's also a (deprecated) way to use a different dashboard: add `app/views/dashboard/custom_dashboard.php` to your Munkireport installation and it will show `custom_dashboard.php` instead of the default dashboard.


### Extend Munkireport

One of the goals of this version of munkireport is to make it easier to extend the base install with your own data/widgets. Although there is still a lot of work to be done to make munkireport truly customizable, some things are in place to modify things.

* [[How-to-create-a-widget]]
* [[How-to-create-a-module]]


## Screenshots

### Dashboard view
![Dashboard view](https://github.com/munkireport/munkireport-php/wiki/assets/pics/dashboard.png)

### Reports view
![Reports view](https://github.com/munkireport/munkireport-php/wiki/assets/pics/reports.png)

### Munki list view
![Reports view](https://github.com/munkireport/munkireport-php/wiki/assets/pics/munki_list.png)


### Warranty list view
![Reports view](https://github.com/munkireport/munkireport-php/wiki/assets/pics/warranty_list.png)