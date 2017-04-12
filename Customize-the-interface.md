Sometimes you want to change some things about Munkireport so that it better represents your environment. But you don't want to apply that change every time there is an upgrade. For this you can add some customisation settings to `config.php`:

* `$conf['dashboard_layout']` allows for a different layout of the dashboard; add or delete widgets that appear on the dashboard
* `$conf['custom_css']` allows you to add a relative path to a custom css file to override the default css.
* `$conf['hide_inactive_modules']` when true, modules that are not in conf['modules'] will not be shown in the 'Listings' menu.
* `$conf['view_path']` allows you to change the directory that MR uses to search for the view files, you need to have all view files available in the new location. NOTE: If there's an upgrade that affects the view files, you need to take care of that yourself.
* `$conf['custom_js']` allows you to add a relative path to a custom js file to override the default css.

Sample custom.js file:

	// may need to run localStorage.clear(); to see changes made in this file

	// expand all scrolling widgets
	$('.scroll-box').removeClass('scroll-box')

	// Set default displaylength to all (which is -1)
	$.fn.dataTable.defaults.iDisplayLength = -1;

	$(document).on('appReady', function(e, lang) {
    
    // Add buttons to title bar
    $('input.mr-computer_name_input')
		.next()
		.prepend('<a data-toggle="tab" class="btn btn-default" href="#storage-tab">Stroage</a>')
		.prepend('<a data-toggle="tab" class="btn btn-default" href="#profile-tab">Profile</a>')
		.prepend('<a data-toggle="tab" class="btn btn-default" href="#power-tab">Power</a>')
		.prepend('<a data-toggle="tab" class="btn btn-default" href="#gsx-tab">GSX</a>')
		.prepend('<a data-toggle="tab" class="btn btn-default" href="#filevault-tab">Filevault</a>')
		.prepend('<a data-toggle="tab" class="btn btn-default" href="#displays-tab">Displays</a>')
		.prepend('<a data-toggle="tab" class="btn btn-default" href="#directory-tab">Directory</a>')
		.prepend('<a data-toggle="tab" class="btn btn-default" href="#wifi-tab">WiFi</a>')
		.prepend('<a data-toggle="tab" class="btn btn-default" href="#network-tab">Network</a>')
		.prepend('<a data-toggle="tab" class="btn btn-default" href="#location-tab">Location</a>')
		.prepend('<a data-toggle="tab" class="btn btn-default" href="#inventory-items">Inventory Items</a>')
		.prepend('<a data-toggle="tab" class="btn btn-default" href="#third-party-software">Third Party Software</a>')
		.prepend('<a data-toggle="tab" class="btn btn-default" href="#apple-software">Apple Software</a>')
		.prepend('<a data-toggle="tab" class="btn btn-default" href="#munki">Managed Software</a>')
		.prepend('<a data-toggle="tab" class="btn btn-default" href="#summary">Summary</a>');

	})

There's also a (deprecated) way to use a different dashboard: add `app/views/dashboard/custom_dashboard.php` to your Munkireport installation and it will show `custom_dashboard.php` instead of the default dashboard.


### Extend Munkireport

One of the goals of this version of munkireport is to make it easier to extend the base install with your own data/widgets. Although there is still a lot of work to be done to make munkireport truly customizable, some things are in place to modify things.

* [[How-to-create-a-widget]]
* [[How-to-create-a-module]]