Modules are self-contained pieces of code that add functionality to munkireport without changing the core.

## Anatomy of a module

A module is a directory that contains one ore more directories and files. Some of these have a special purpose. Let's take a look at the disk_report module (app/modules/disk_report) to see what is going on:

* disk_report
    * disk_report_controller.php
    * disk_report_model.php
    * scripts
        * disk_info
        * install.sh
        * uninstall.sh

### Controller

The controller file can be used to create/retrieve/update/delete data from munkireport. The controller file is named: `<module_name>_controller.php`. To access the controller you can visit http://your.munkireport.server/index.php?/module/<module_name>

### Install and Uninstall

install.sh is included in the munkireport install script if this module is enabled. You can use install.sh to:

* put the files in place to collect the data that you need
* configure the client to send this data to the reporting server

As install.sh is included in the main install script, there are some variables available:

```bash
${MUNKIPATH} - contains the path to the munki directory (usually /usr/local/munki/)
${PREFPATH} - contains the path to the munkireport preferences file
${BASEURL} - the url to the reporting server, you need to add index.php? to this string
${CURL} - path to curl with some sane options
```