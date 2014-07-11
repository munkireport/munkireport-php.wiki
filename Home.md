Although Munkireport-php has a version number that starts with 2, this is at the moment mostly beta level software. The main reason it starts with 2 is to signify the break with the previous version which is still hosted at googlecode. 

[[roadmap]]

### Features

* [[Features]]
* [[Performance]]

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
![Dashboard view](https://raw.github.com/wiki/munkireport/munkireport-php/assets/pics/dashboard.png)

### Reports view
![Reports view](https://raw.github.com/wiki/munkireport/munkireport-php/assets/pics/reports.png)

### Munki list view
![Reports view](https://raw.github.com/wiki/munkireport/munkireport-php/assets/pics/munki_list.png)


### Warranty list view
![Reports view](https://raw.github.com/wiki/munkireport/munkireport-php/assets/pics/warranty_list.png)