Modules are self-contained pieces of code that add functionality to munkireport without changing the core.

## Anatomy of a module

A module is a directory that contains one ore more directories and files. Some of these have a special purpose. Let's take a look at the disk_report module to see what is going on:

* app
    * modules
        * disk_report
            * disk_report_controller.php
            * disk_report_model.php
            * scripts
                * disk_info
                * install.sh
                * uninstall.sh